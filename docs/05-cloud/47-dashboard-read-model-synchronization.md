# Dashboard Read Model Synchronization

## Problem

An analytics dashboard depends on time-entry data from an external project-management service. Preparing all historical data during a user request can make the first load slow and couples dashboard availability to a large synchronization operation.

The goal was to prepare data in the background, reuse a versioned read model for dashboard requests, and continue applying recent changes without rebuilding the full history each time.

## Context

The synchronization flow is hosted in the backend and uses a local monthly read model:

```text
Background worker
      ↓
Synchronization coordinator
      ↓
External source + incremental refresher
      ↓
Monthly read model and revision state
      ↓
Dashboard request and sync status
```

Preparation can be disabled through configuration. The worker also observes the application shutdown token.

## Investigation

The implementation separates three concerns: recurring orchestration, incremental change retrieval, and the persisted read-model state. The worker creates a dependency-injection scope for each cycle. The coordinator acquires a database-backed lease before preparing data so multiple application instances do not independently perform the same background work.

The incremental updater serializes refreshes inside its process, uses a bounded query window, validates that returned updates belong to the requested range, and applies changes against the state it read. Conflicts are retried a limited number of times before the cycle is reported as incomplete.

## Root Cause

The central issue was synchronization work being part of the interactive dashboard path. Repeated full-history preparation creates avoidable work and can make response time depend on the external service and historical volume.

## Solution

The backend now supports periodic background preparation of missing monthly snapshots, incremental updates from a persisted checkpoint, and revision checks before a prepared result is treated as current.

The coordinator:

1. Checks that preload and background synchronization are enabled.
2. Acquires a lease keyed to the configured source.
3. Applies an overall timeout and prepares months that are missing from the read model.
4. Runs incremental refresh and periodically reconciles a month to account for changes that may not arrive through the incremental feed.
5. Verifies that expected months and the revision remain consistent.
6. Releases the lease in a `finally` block; a lease also has an expiry if release fails.

The worker catches cycle-level failures, records a warning, and leaves later cycles able to resume pending work.

## Why This Solution

Background preparation keeps expensive work away from interactive requests. Monthly snapshots bound the preparation unit, while revision state prevents serving a read model as current when its source has changed. A database lease coordinates multiple service instances; a process-local semaphore alone would not do that.

## Technical Decisions

### Incremental checkpoint

The updater advances through bounded time windows and uses a small overlap before the checkpoint to reduce the chance of missing boundary updates. It validates the external response before applying it.

### Lease and revision

The lease limits duplicate background ownership. Revision checks identify whether a prepared model still corresponds to the current source revision.

### Reconciliation

One month is revisited per cycle after the configured age threshold. This provides a path to detect changes such as deletions that may not be represented by the incremental update feed.

### Bounded work

The worker interval, source query timeout, synchronization timeout, and lease expiry all have bounds. Cancellation is propagated to stop work during application shutdown.

## Technical Flow

```text
Periodic timer
    ↓
Create DI scope
    ↓
Acquire source lease
    ↓
Prepare missing months ──→ Incremental source query
    ↓                              ↓
Monthly snapshots ←──── Apply against checkpoint/revision
    ↓
Reconcile one older month
    ↓
Verify prepared state and release lease
```

## Result

The dashboard has a background path that prepares missing history, keeps a revision-aware read model, and resumes incomplete work on a later cycle. The codebase includes focused tests for read-model behavior, incremental updates, background synchronization, refresh use cases, and authorization. This report describes the implemented design; it does not claim a measured production latency improvement.

## Code example

This excerpt comes from the coordinator. The lease prevents competing workers from synchronizing the same source. The `finally` block releases it even when preparation fails; an expiry provides recovery if release cannot complete.

```csharp
if (!await repository.TryAcquireBackgroundLeaseAsync(
        sourceKey, owner, now,
        now + QueryTimeout + TimeSpan.FromMinutes(2), ct))
    return;

using var deadline = CancellationTokenSource.CreateLinkedTokenSource(ct);
deadline.CancelAfter(QueryTimeout);
try
{
    // Refresh and verify the source before preparing missing monthly snapshots.
    await refresher.RefreshAsync(deadline.Token);
    // The coordinator prepares missing months and reconciles one older month here.
    await refresher.RefreshAsync(deadline.Token);
}
finally
{
    using var release = new CancellationTokenSource(TimeSpan.FromSeconds(5));
    try
    {
        await repository.ReleaseBackgroundLeaseAsync(sourceKey, owner, release.Token);
    }
    catch (Exception ex)
    {
        logger.LogWarning(ex, "Dashboard sync lease will expire automatically.");
    }
}
```

## Lessons Learned

- Background work needs durable coordination when the application can run in more than one instance.
- Incremental updates need checkpoints, bounded windows, conflict handling, and a reconciliation strategy.
- A prepared read model should expose freshness state instead of implying that cached data is always current.
- Timeouts and cancellation are part of the synchronization contract, not optional cleanup.

## Engineering Takeaway

Moving work to a background service is only the first step. Reliable read-model preparation also needs ownership, resumability, freshness checks, and a way to detect changes that the incremental feed does not report.
