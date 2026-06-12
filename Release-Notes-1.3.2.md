# JamIssue 1.3.2

## Summary

1.3.2 documents the KTO tourism contract consumption slice for the Web repo.

This release note records the implementation merged by PR #391 into the
`typescript-coverage-95` branch. It is not a claim that the work has been
merged into `main`.

## Release Metadata

| Item | Value |
| --- | --- |
| Version | `1.3.2` |
| Status | GitHub Release |
| Release note date | 2026-06-12 |
| Tag | `release-v1.3.2` |
| Base branch | `typescript-coverage-95` |
| Implementation commit | `cb7e858112d3eadb0556065401167270d1532709` |
| Merge commit | `514a6689f0d217548c3cf6af473af12ba11aae54` |
| Pull request | [#391](https://github.com/STH-1-Class-One-Group/JamIssue/pull/391) |
| Tracking issue | [#390](https://github.com/STH-1-Class-One-Group/JamIssue/issues/390) |
| GitHub Release | [JamIssue 1.3.2](https://github.com/STH-1-Class-One-Group/JamIssue/releases/tag/release-v1.3.2) |

## Included Web Repo Changes

- Added Worker public read endpoint `GET /api/tourism/places`.
- Added tourism read domain, repository, mapper, route registration, runtime limits, and stable empty response behavior when KTO schema is unavailable.
- Added Front public contract types and `getTourismPlaces(params)` API client.
- Added `행사 / 관광장소` segmentation inside the existing event tab without adding a new bottom tab.
- Kept KTO tourism cards separate from curated map places; curated linkage is read only through `isCurated` and `curatedPlace`.
- Corrected event reads so `/api/festivals` and `/api/banner/events` preserve their public shape while using the configured public event source and excluding stale rows.

## Public API Contract

### `GET /api/tourism/places`

Front consumes KTO tourism places only through the Worker public API.

Supported filters:

- `category`
- `district`
- `ktoContentTypeId`
- `ktoFacet`
- `limit`, default `50`, maximum `100`

Response includes:

- `sourceReady`
- `sourceName`
- `importedAt`
- `facets`
- `items`

The public item allowlist includes fields such as `id`, `name`, `category`,
KTO content/category labels, `district`, addresses, `sourcePageUrl`,
coordinates, `sourceUpdatedAt`, `isCurated`, and safe `curatedPlace`.

Forbidden fields remain internal and must not be exposed in public JSON:

- `kto_place_id`
- raw payloads
- normalized payloads
- service keys
- secret-bearing URLs

## Front Responsibility

- Front does not call KTO/OpenAPI directly.
- Front does not call Supabase directly.
- Front does not know `public_event` or `kto_place` row mapping.
- Front renders tourism places from Worker public response only.
- Front creates map markers only when latitude and longitude are finite numbers.

## Validation Evidence

- `npm.cmd run test:unit`: passed.
- `npm.cmd run typecheck`: passed.
- `npm.cmd run smoke`: passed, 9/9 public checks.
- `npm.cmd run smoke:worker-tourism`: passed against `https://api.daejeon.jamissue.com/api/tourism/places?limit=3` with `sourceReady: true` and `itemCount: 3`.
- PR #391 CodeQL checks passed.

## Scope Boundaries

This release note does not include:

- Admin-owned KTO DB migrations.
- Front direct KTO/OpenAPI calls.
- Front direct Supabase calls.
- KTO sync/import buttons in Front.
- A new bottom navigation tab.
- Full AppHeader/SubNav/BottomTabBar shell redesign.
- A claim that PR #391 is merged into `main`.

## Related Documents

- [KTO Tourism Contract Consumption](KTO-Tourism-Contract-Consumption)
- [Release Notes](Release-Notes)
- [API Compatibility Policy](API-Compatibility-Policy)
- [MSA Service Ownership](MSA-Service-Ownership)
