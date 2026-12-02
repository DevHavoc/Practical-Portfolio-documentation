# Field-Level Sensitive Data Visibility

## Problem

Several screens and exports contain fields with different sensitivity levels. A single broad permission can expose more than a user needs, while hiding an entire response makes ordinary operational information unnecessarily difficult to use.

The goal was to apply field-level visibility consistently to API responses and exports, while recording which sensitive fields were included in an export.

## Context

The implementation uses a shared visibility object in the application layer:

```text
Authenticated claims
        ↓
Effective permission categories
        ↓
SensitiveDataVisibility
        ↓
Response projections and export fields
        ↓
Export audit record
```

Permission categories are resolved through active user/group assignments and active data categories. Administrators receive unrestricted visibility; unauthenticated or invalid identities receive no sensitive-field grants.

## Investigation

The response path was reviewed for more than whether a field is present. Hiding a value can still leak information through ordering, identifiers, derived totals, or correlated fields. For example, exposing an individual cost while hiding the corresponding hours and hourly rate can reveal the hidden value through arithmetic.

Exports were treated as a separate disclosure path because the fields included in a downloaded file may differ from the default screen projection.

## Root Cause

The key risk was treating authorization as a screen-level decision. A user could have permission to view a record but not every personal, financial, or confidential field within it. A coarse access check does not express that distinction and can permit indirect disclosure through derived values.

## Solution

A reusable visibility policy resolves effective field grants and provides projection helpers for identity, financial, and operational data. Response projections mask names, usernames, and e-mail addresses when the corresponding grants are absent. Financial projections conditionally omit sensitive amounts and details, suppress dependent values where their combination could reveal hidden data, and avoid preserving a sensitive ranking when some values are hidden.

For exports, the application records the set of complete sensitive fields included, along with screen, format, user, and timestamp. Fields that were masked or absent are not recorded as fully disclosed values.

## Why This Solution

Field-level projection keeps a response useful while reducing disclosure. Centralizing the policy makes rules easier to apply consistently across use cases. Recording export disclosures provides an audit trail for a path that often bypasses ordinary screen visibility expectations.

## Technical Decisions

### Default deny for sensitive categories

A valid identity receives only its effective grants. Missing or invalid identity claims do not produce a permissive result.

### Projection at the application boundary

DTOs are projected before they leave the application path, avoiding reliance on the UI to hide fields that the API already sent.

### Preventing inference through correlated fields

Visibility is evaluated across related values. A value is omitted when another permitted field would allow it to be derived, and records are reordered when the original ordering could reveal a hidden ranking.

### Export audit

Only complete sensitive fields included in the generated file are recorded as disclosures. This keeps the audit record aligned with the actual output.

## Technical Flow

```text
Request identity
     ↓
Resolve effective grants
     ↓
Load domain records
     ↓
Project/mask each sensitive field
     ↓
Generate API response or export
     ↓
Record complete sensitive export fields
```

## Result

The implementation supports field-level visibility for identity and financial projections and records sensitive data included in exports. The rule is applied in the backend so clients do not receive fields they are not authorized to see. The report intentionally uses generalized categories and omits company-specific permission identifiers and business data.

## Code example

Visibility is resolved from the authenticated identity and its effective grants. Missing identity defaults to no sensitive access; administrators follow an explicit unrestricted path.

```csharp
public async Task<SensitiveDataVisibility> GetVisibilityAsync(CancellationToken ct)
{
    if (claims.GetUserId() is not int userId || userId <= 0)
        return new SensitiveDataVisibility(admin: false, codes: []);

    if (claims.IsAdmin())
        return SensitiveDataVisibility.Unrestricted;

    var grants = await repository.GetEffectiveCodesAsync(userId, ct);
    return new SensitiveDataVisibility(admin: false, codes: grants);
}
```

## Lessons Learned

- Authorization must account for inference through combinations of fields, not just individual values.
- UI hiding is not an access-control boundary.
- Exports need their own audit treatment because they create a durable copy outside the application screen.
- Masking should be explicit in the returned projection and consistently applied to nested and audit-related identity fields.

## Engineering Takeaway

Useful access control can be granular without making every response all-or-nothing. A shared policy, careful response projection, and explicit export auditing provide a practical way to reduce disclosure while retaining operational value.
