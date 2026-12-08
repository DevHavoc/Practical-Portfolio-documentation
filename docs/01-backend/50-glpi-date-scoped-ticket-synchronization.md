# Date-Scoped GLPI Ticket Synchronization

## Problem

An internal operations platform needed to import GLPI tickets for use in its own workflows. Operators needed to choose which opening dates to synchronize, while the application had to preserve previously imported tickets outside that period.

## Context

The platform uses SAPUI5, an ASP.NET Core API, EF Core, and PostgreSQL. Connection settings and ticket operations live on separate screens. The settings screen handles credentials and connection testing. The ticket screen provides synchronization, search, sorting, pagination, and detail expansion.

## Investigation

Filtering a saved list and limiting an import are separate operations. A list filter changes which local rows are visible. An import filter must reach the upstream API before the first page is fetched and stay in effect for every subsequent page. Otherwise, a one-day selection can look correct in the UI while still downloading and storing the entire upstream history.

The second risk was persistence. A full refresh can replace the whole local snapshot. A partial refresh has to replace only the selected date range and reconcile incoming tickets by their external IDs if their opening dates have changed.

## Solution

- The ticket toolbar sends optional start and end dates with the synchronization request. Either bound can be used independently. Leaving both empty keeps the full-refresh behavior.
- The integration validates the range and applies it to the GLPI query by opening date. Both dates are inclusive as calendar days, and the service checks that returned timestamps fall inside the requested period before writing.
- The repository updates the selected slice in a transaction, reconciles records by external ticket ID, and records the last successful synchronization. A version check prevents an outdated request from overwriting a newer refresh or settings change.
- Application and user tokens are protected before storage. Viewing or editing the integration is controlled by server-side authorization, and administrative actions require the administrator role.
- The ticket grid starts with the newest records. Search, sorting and pagination work against the saved data. Expanding a row loads the description on demand.

## Technical Flow

```text
SAPUI5 date selection
    → Authorized REST request
    → Range validation
    → Paginated GLPI query scoped by opening date
    → Transactional refresh of the selected PostgreSQL slice
    → Updated ticket list and last synchronization timestamp
```

## Result

I verified the integration with a live GLPI instance and a local PostgreSQL database. Starting from an empty local ticket table, I synchronized a single calendar day. The service imported **12 tickets**, and a database query confirmed **zero records outside that day**.

The live check verified import and persistence through the synchronization service. The browser click path and production deployment were outside that validation.

## Code example

This standalone C# example illustrates the inclusive opening-date rule used to verify fetched records before persistence. It uses calendar dates in the source system’s time zone. The upstream query applies the same bounds separately.

```csharp
static bool IsWithinOpeningPeriod(
    DateTime sourceOpeningTime,
    DateOnly? startDate,
    DateOnly? endDate)
{
    var openingDate = DateOnly.FromDateTime(sourceOpeningTime);

    if (startDate is { } start && openingDate < start)
        return false;

    if (endDate is { } end && openingDate > end)
        return false;

    return true;
}
```

## Lessons Learned

- A list can appear correctly filtered even when the importer fetches too much. An empty destination table and a query for out-of-range rows make the difference measurable.
- Calendar-day boundaries need to be applied consistently at the toolbar, API, upstream query, and persistence layers.
- A targeted refresh still needs to account for stable external IDs when records move between date ranges.
