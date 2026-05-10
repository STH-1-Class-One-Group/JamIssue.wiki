# JamIssue 1.2.8

## 릴리즈 메타

| 항목 | 값 |
| --- | --- |
| 상태 | 정식 릴리즈 |
| 릴리즈 날짜 | 2026-05-10 |
| 태그 | `release-v1.2.8` |
| 기준 commit | `ee7bde3f76f0d700ff774e2527b2061ce68d0108` |
| GitHub Release | [JamIssue 1.2.8](https://github.com/STH-1-Class-One-Group/JamIssue/releases/tag/release-v1.2.8) |
| 비교 기준 | `1.2.7 / c6e1db0f36baeb7232c475ba35639a29133a12e9..ee7bde3f76f0d700ff774e2527b2061ce68d0108` |

## 요약

1.2.8은 1.2.7 이후 렌더링 낭비를 더 줄이고, production secret 검증과 GitHub Security alert 대응을 포함해 Worker-first 백엔드 안정성을 보강한 릴리즈입니다.

## 사용자 관점 변화

- 피드, 코스, 리뷰 탐색 흐름에서 불필요한 배열 복사와 렌더링 비용을 줄여 화면 반응성을 개선했습니다.
- 리뷰 목록과 마이페이지 편집 화면의 render-skip 경계를 보강해 입력 중 주변 카드가 함께 흔들리는 상황을 줄였습니다.
- 사용자-facing API path, 응답 shape, DB schema는 변경하지 않았습니다.

## 운영/보안/품질 변화

- Worker runtime contract, base data read-model, review domain, account/community/admin, routing runtime 경계를 route, service/use-case, repository/adapter, mapper/assembler 기준으로 정리했습니다.
- production/staging 환경에서 session/JWT secret을 명시적으로 요구하도록 검증을 강화했습니다.
- `postcss`를 `8.5.10`으로 올리고 Worker error response에서 stack/Error detail 노출을 차단해 Dependabot과 CodeQL open alert를 0건으로 정리했습니다.
- 리뷰 상세 이동 로딩 가드와 auth-cookie 환경 동작 문서를 보강했습니다.
- Worker tracked-source one-line blob 방지, route boundary, response shape, owner/403/security 회귀 테스트를 보강했습니다.

## 포함 PR / 커밋

| 구분 | 제목 | merge/tag SHA | 해결 이슈 |
| --- | --- | --- | --- |
| PR #214 | Stabilize auto-load callback without ReviewList null props | `e20d7c7` | 명시된 closing issue 없음 |
| PR #217 | Stabilize ReviewList item active-state props | `0efabf0` | 명시된 closing issue 없음 |
| PR #218 | Require explicit production auth secrets | `dd3dc62` | 명시된 closing issue 없음 |
| PR #219 | Add unit tests for filterPlacesByCategory | `24e1d8e` | 명시된 closing issue 없음 |
| PR #220 | Optimize place lookup in getRoutePreviewPlaces | `9f51bbc` | 명시된 closing issue 없음 |
| PR #223 | Optimize array lookup in reviewNavigation.ts | `cc1e2d1` | 명시된 closing issue 없음 |
| PR #224 | Record Worker SOLID baseline gate | `64bd982` | #200 |
| PR #225 | Type Worker runtime dependency boundaries | `4583b15` | #201 |
| PR #226 | Split Worker base data read model | `cdf774a` | #202 |
| PR #227 | Split Worker review domain service | `93d13f7` | #203 |
| PR #228 | Split Worker account community admin boundaries | `21dd8d5` | #204 |
| PR #229 | Refactor Worker routing runtime boundaries | `3da0fdd` | #205 |
| PR #230 | Document Worker SOLID hardening traceability | `0507f77` | #206 |
| PR #233 | Fix GitHub security alerts | `b1171d1` | #232 |
| PR #235 | Fix remaining Dependabot and CodeQL alerts | `90fa884` | #234 |
| PR #236 | Harden review navigation load guards, clarify auth-cookie env behavior, and fill regression test/docs gaps | `ee7bde3` | 명시된 closing issue 없음 |

## 검증 근거

- main CI 성공: https://github.com/STH-1-Class-One-Group/JamIssue/actions/runs/25618502792
- production-smoke 성공: https://github.com/STH-1-Class-One-Group/JamIssue/actions/runs/25618502786
- CodeQL 성공: https://github.com/STH-1-Class-One-Group/JamIssue/actions/runs/25618502650
- CodeQL 성공: https://github.com/STH-1-Class-One-Group/JamIssue/actions/runs/25618502554
- GitHub Security API 기준 open Dependabot alert 없음, open code scanning alert 없음.

## 제외 범위

- 1.2.7에 포함된 PR #207~#213은 이번 릴리즈 범위에서 제외합니다.
- 정식 GitHub Release/tag 생성 이후 문서화한 릴리즈이며, 앱 코드 변경은 포함하지 않았습니다.

## 관련 문서

- [릴리즈 노트 인덱스](Release-Notes)
- [배포 런북](Deploy-Runbook)
- [개발 가이드](Development-Guide)
- [리팩터 로드맵](Refactor-Roadmap)
- [API 호환성 정책](API-Compatibility-Policy)
