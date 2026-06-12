# JamIssue 1.3.2

## 요약

1.3.2는 KTO 관광장소 contract를 Web repo가 Worker public API로 소비하도록 정리한 릴리즈입니다.

이 릴리즈는 PR #391 구현과 PR #394/#395 문서화를 포함한 `typescript-coverage-95` 기준 릴리즈입니다. 현재 `main` 병합 릴리즈로 표기하지 않습니다.

## 릴리즈 메타데이터

| 항목 | 값 |
| --- | --- |
| 버전 | `1.3.2` |
| 상태 | GitHub Release |
| 릴리즈 노트 작성일 | 2026-06-12 |
| 태그 | `release-v1.3.2` |
| 기준 브랜치 | `typescript-coverage-95` |
| 릴리즈 대상 커밋 | `e6fd3517e5ea1a8f98ba2793037b092d0efc086b` |
| 구현 커밋 | `cb7e858112d3eadb0556065401167270d1532709` |
| 구현 병합 커밋 | `514a6689f0d217548c3cf6af473af12ba11aae54` |
| 구현 PR | [#391](https://github.com/STH-1-Class-One-Group/JamIssue/pull/391) |
| 문서 PR | [#394](https://github.com/STH-1-Class-One-Group/JamIssue/pull/394), [#395](https://github.com/STH-1-Class-One-Group/JamIssue/pull/395) |
| 추적 이슈 | [#390](https://github.com/STH-1-Class-One-Group/JamIssue/issues/390) |
| GitHub Release | [JamIssue 1.3.2](https://github.com/STH-1-Class-One-Group/JamIssue/releases/tag/release-v1.3.2) |

## 포함된 Web repo 변경

- Worker public read endpoint `GET /api/tourism/places`를 추가했습니다.
- tourism read domain, repository, mapper, route registration, runtime limit을 추가했습니다.
- KTO schema가 없을 때도 안정적으로 빈 응답을 반환하도록 처리했습니다.
- Front public contract type과 `getTourismPlaces(params)` API client를 추가했습니다.
- 기존 `행사` 탭 안에 `행사 / 관광장소` segment를 추가했습니다.
- 새 bottom tab은 추가하지 않았습니다.
- KTO 관광장소 card는 기존 curated map 장소와 섞지 않습니다.
- curated 연결 여부는 `isCurated`와 `curatedPlace`만 기준으로 사용합니다.
- `/api/festivals`, `/api/banner/events`의 public response shape는 유지하면서 configured public event source와 stale row 제외 조건을 반영했습니다.

## Public API contract

### `GET /api/tourism/places`

Front는 KTO 관광장소를 Worker public API를 통해서만 소비합니다.

지원 filter:

- `category`
- `district`
- `ktoContentTypeId`
- `ktoFacet`
- `limit`, 기본 `50`, 최대 `100`

응답에는 다음 top-level field가 포함됩니다.

- `sourceReady`
- `sourceName`
- `importedAt`
- `facets`
- `items`

item public allowlist에는 `id`, `name`, `category`, KTO content/category label, `district`, 주소, `sourcePageUrl`, 좌표, `sourceUpdatedAt`, `isCurated`, 안전한 `curatedPlace` projection이 포함됩니다.

다음 field는 public JSON에 노출하지 않습니다.

- `kto_place_id`
- raw payload
- normalized payload
- service key
- secret-bearing URL

## Front 책임

- Front는 KTO/OpenAPI를 직접 호출하지 않습니다.
- Front는 Supabase를 직접 호출하지 않습니다.
- Front는 `public_event`나 `kto_place` row mapping을 알지 않습니다.
- Front는 Worker public response만 기준으로 관광장소를 렌더링합니다.
- 지도 marker는 latitude와 longitude가 finite number일 때만 생성합니다.

## 검증 근거

- `npm.cmd run test:unit`: 통과
- `npm.cmd run typecheck`: 통과
- `npm.cmd run smoke`: 9/9 public check 통과
- `npm.cmd run smoke:worker-tourism`: `https://api.daejeon.jamissue.com/api/tourism/places?limit=3` 기준 통과
- deployed Worker smoke 결과: `sourceReady: true`, `itemCount: 3`
- PR #391 CodeQL checks: 통과
- PR #394/#395 문서 PR: 병합 완료

## 제외 범위

이 릴리즈에는 다음을 포함하지 않습니다.

- Admin-owned KTO DB migration
- Front direct KTO/OpenAPI call
- Front direct Supabase call
- Front KTO sync/import button
- 새 bottom navigation tab
- 전체 AppHeader/SubNav/BottomTabBar shell redesign
- PR #391이 `main`에 병합됐다는 주장

## 관련 문서

- [KTO Tourism Contract Consumption](KTO-Tourism-Contract-Consumption)
- [Release Notes](Release-Notes)
- [API Compatibility Policy](API-Compatibility-Policy)
- [MSA Service Ownership](MSA-Service-Ownership)
