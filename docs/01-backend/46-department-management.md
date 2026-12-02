# Department Management with Hierarchy and Lifecycle Rules

## Problem

An internal management platform needed a dedicated department catalog that could be linked to organizational records and teams. The feature had to support hierarchy, an optional responsible user, active and inactive states, and safe deletion without breaking existing relationships.

The main engineering challenge was keeping the business rules consistent across the user interface, API, application layer, repository, and PostgreSQL constraints.

## Context

The implementation follows the platform's layered structure:

```text
SAPUI5 UI
   ↓
REST API and authorization
   ↓
Application use case
   ↓
Repository
   ↓
Entity Framework Core
   ↓
PostgreSQL
```

Departments are referenced by other organizational records. Existing data also needed to remain usable while the new catalog and relationships were introduced.

## Investigation

The feature was traced end to end. The application use case owns validation and user-facing outcomes; the repository owns persistence and relationship checks; the database provides constraints for invariants that must hold even when requests race.

The repository uses no-tracking queries for lists and tracked retrieval for edits. That distinction matters because the DbContext is configured for no-tracking queries by default: loading an entity for mutation without explicitly tracking it can make an edit appear successful while leaving the database unchanged.

## Root Cause

The underlying design risk was treating department data as a simple lookup. In practice it has a lifecycle and graph relationships. Without explicit rules, the application could accept duplicate names, inactive parent departments, hierarchy cycles, inactive responsible users, or deletion of a department still referenced elsewhere.

## Solution

The feature was implemented across the application and persistence layers:

- Names are trimmed, required, limited to 100 characters, and checked case-insensitively for duplicates.
- A responsible user must be active when a new or changed assignment is made.
- Parent selection checks that the parent is active and walks the hierarchy to reject cycles.
- Changing active status is guarded by the relevant authorization rule.
- Deletion is permitted only when no organizational record, team, or child department references the department. Otherwise the record can be inactivated to preserve history.
- Created and updated timestamps and actor identifiers are stored for auditability.
- Database constraints back up uniqueness and hierarchy/link invariants.
- The UI follows the application's standard confirmation and success-feedback patterns.

## Why This Solution

Validation in the use case gives clear feedback for ordinary requests. Database constraints remain necessary because application-level duplicate checks alone cannot prevent concurrent requests from creating the same value. Restrictive deletion preserves historical references, while inactivation provides a reversible lifecycle operation.

## Technical Decisions

### Explicit tracking for mutation

List operations remain no-tracking. Single-record retrieval for edits uses tracking so EF Core persists changes under the application's global no-tracking default.

### Defensive deletion

The repository checks known relationships before deletion and handles database foreign-key restrictions as a conflict. The UI can guide the user toward inactivation instead of losing the association history.

### Hierarchy validation at two layers

The use case rejects cycles before saving, while database-level constraints protect the invariant against other write paths.

## Technical Flow

```text
Create or edit request
        ↓
Permission and field validation
        ↓
Duplicate, user, parent, and cycle checks
        ↓
Tracked entity update
        ↓
PostgreSQL constraints
        ↓
Result returned to the SAPUI5 module
```

## Result

Department management became a first-class feature with hierarchy, responsible-user assignment, status control, audit fields, and guarded deletion. The migration and representative legacy-data cases were exercised against a disposable PostgreSQL fixture. The production database was not migrated as part of that validation, and browser-level visual behavior was not independently confirmed.

## Code example

This excerpt shows the case-insensitive uniqueness check before persistence. The database constraint remains necessary to protect concurrent requests.

```csharp
var name = request.Name?.Trim() ?? string.Empty;
if (name.Length is < 1 or > 100)
    return Result<int>.Failure("Enter a name with up to 100 characters.");

var rows = await repository.ListAsync(ct);
if (rows.Any(x => x.Id != id &&
    string.Equals(x.Name.Trim(), name, StringComparison.OrdinalIgnoreCase)))
{
    return Result<int>.Failure("A department with this name already exists.", 409);
}
```

## Lessons Learned

- A no-tracking default requires explicit tracking at write boundaries.
- A pre-save duplicate check improves feedback but does not replace a unique database constraint.
- Deletion rules should reflect the domain's historical relationships, not only the current screen.
- Migration probes must use disposable data and must not be presented as production migration evidence.

## Engineering Takeaway

A reliable catalog feature is defined by its relationships and lifecycle, not just by its form fields. The strongest implementation combines readable application validation, persistence-aware repository behavior, and database constraints.
