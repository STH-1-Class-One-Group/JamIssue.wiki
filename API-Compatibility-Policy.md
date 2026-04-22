# API Compatibility Policy

This page defines the backend/API compatibility policy for JamIssue.

The mobile app may live in a separate repository, but the API implementation and backend behavior are owned here. This wiki page is the source of truth for how the shared backend must remain safe for both the web app and the mobile app.

## Ownership

- This repository owns the backend API, database behavior, authentication flow, notification flow, and public data behavior.
- The mobile app repository is a consumer of this backend.
- API compatibility rules must be enforced in this repository, not only in the mobile app repository.
- The mobile app may keep consumer-side tests, but provider-side compatibility must be guarded here.

## Compatibility Rules

Backend changes must be additive by default.

Do not make these changes without an explicit compatibility plan:

- Remove an existing response field.
- Rename an existing response field.
- Change a field type.
- Change enum/string values that clients already depend on.
- Change success status codes.
- Change error response shape.
- Change authentication/session behavior.
- Change notification event names or payload shapes.
- Change pagination cursor semantics.
- Change public data visibility behavior.

Preferred change pattern:

- Add a new field instead of renaming/removing an old field.
- Add a new endpoint instead of changing an existing endpoint incompatibly.
- Keep old fields until both web and mobile are migrated.
- Mark fields as deprecated in documentation before removal.
- Keep error objects stable and add detail fields only when needed.

## Provider-Side Contract Tests

This repository should keep tests for API contracts that both clients depend on.

Priority endpoints:

- `GET /api/bootstrap`
- `GET /api/map/bootstrap`
- `GET /api/auth/me`
- `GET /api/my`
- `GET /api/reviews`
- `POST /api/reviews`
- `GET /api/reviews/{review_id}/comments`
- `POST /api/reviews/{review_id}/comments`
- `GET /api/routes/community`
- `POST /api/routes`
- `GET /api/my/notifications`
- Notification SSE stream endpoints

Contract tests should verify:

- Required fields exist.
- Field types are stable.
- Empty states are stable.
- Error status and error response shape are stable.
- Pagination fields are stable.
- Auth-required endpoints reject anonymous requests consistently.

## Consumer-Side App Tests

The mobile app repository should keep consumer-side tests for:

- API response parsing.
- Empty state rendering.
- Authentication failure handling.
- Session expiration handling.
- Offline/network error handling.
- Push or realtime notification UI behavior if applicable.

These tests do not replace provider-side tests in this repository. They only verify that the app consumes the shared API correctly.

## Release Discipline

Before merging backend changes in this repository:

- Run backend tests.
- Run API-related regression tests.
- Keep `main` CI green.
- Keep smoke and protected-smoke green.
- Check CodeQL findings.
- Check Dependabot alerts.
- Confirm the change is backward-compatible for both web and mobile.

If a breaking change is unavoidable:

- Create a migration plan first.
- Update this wiki.
- Update the mobile app repository.
- Deploy additive compatibility first.
- Remove old behavior only after both clients no longer use it.

## Data Quality Policy

Backend reliability also depends on data quality.

Important checks:

- Places must have valid coordinates.
- Public places must have required display fields.
- Representative images should be valid or intentionally absent.
- Hidden places must not appear in public bootstrap responses.
- Event/festival data should not point to invalid or missing place records.
- Notification records should reference valid users and target entities when applicable.

Data quality scripts and smoke checks should live in this repository because this repository owns the backend and public data pipeline.

## Practical Rule

The web app and mobile app can be developed separately, but they must trust the same backend contract.

Therefore:

- The backend contract is defined here.
- The mobile app consumes that contract.
- Breaking changes must be prevented here before they reach either client.
