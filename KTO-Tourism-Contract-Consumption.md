# KTO Tourism Contract Consumption

## Current Status

The Web repo now has a KTO tourism contract consumption implementation merged
through PR #391 into `typescript-coverage-95`.

This page intentionally does not claim the implementation is merged into
`main`.

## Source Of Truth

| Item | Value |
| --- | --- |
| Web repo PR | [STH-1-Class-One-Group/JamIssue #391](https://github.com/STH-1-Class-One-Group/JamIssue/pull/391) |
| Tracking issue | [#390](https://github.com/STH-1-Class-One-Group/JamIssue/issues/390) |
| Merge commit | `514a6689f0d217548c3cf6af473af12ba11aae54` |
| Base branch | `typescript-coverage-95` |
| Admin contract source | `ClarusIubar/JamIssue_admin` main and wiki contract documents |

## Contract Boundary

Front consumes only Worker public APIs:

- `GET /api/tourism/places`
- `GET /api/festivals`
- `GET /api/banner/events`

Front must not call:

- KTO/OpenAPI directly
- Supabase directly
- Admin-owned import/sync operations

## Tourism Places Endpoint

Endpoint:

```text
GET https://api.daejeon.jamissue.com/api/tourism/places
```

Supported query filters:

- `category`
- `district`
- `ktoContentTypeId`
- `ktoFacet`
- `limit`, default `50`, maximum `100`

Response shape:

```ts
type TourismPlacesResponse = {
  sourceReady: boolean;
  sourceName: string;
  importedAt: string | null;
  facets: TourismFacets;
  items: TourismPlaceItem[];
};
```

## Curated Link Rule

`isCurated` is computed from `kto_place_map_link` presence. It is not a stored
boolean owned by the Front.

When no link exists:

```json
{
  "isCurated": false,
  "curatedPlace": null
}
```

When a link exists, `curatedPlace` exposes only a safe projection such as map
position id, slug, and name.

## Event Tab Rendering

The existing bottom tab structure remains unchanged:

- 지도
- 행사
- 피드
- 코스
- 마이

KTO places are rendered inside the existing `행사` tab through a local
`행사 / 관광장소` segment. KTO tourism cards are not mixed into the curated map
screen.

## Event API Correction

The existing event contracts are preserved:

- `GET /api/festivals -> FestivalCard[]`
- `GET /api/banner/events -> PublicEventBannerResponse`

Worker reads use the configured `jamissue-public-event-feed` source and exclude
`sync_status = stale` rows while preserving the public response shapes.

## Validation Evidence

- `npm.cmd run test:unit`: passed.
- `npm.cmd run typecheck`: passed.
- `npm.cmd run smoke`: passed.
- `npm.cmd run smoke:worker-tourism`: passed against deployed Worker.
- PR #391 CodeQL checks passed.

## Operational Caution

If this work is later promoted to `main`, verify that the current `main` branch
still owns the same Worker shell path. At the time of PR #391, `main` had a
different Worker shell state, so the implementation was merged into
`typescript-coverage-95` instead of `main`.
