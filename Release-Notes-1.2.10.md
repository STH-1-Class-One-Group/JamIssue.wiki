# JamIssue 1.2.10

## 릴리즈 메타

| 항목 | 값 |
| --- | --- |
| 상태 | 정식 릴리즈 |
| 릴리즈 날짜 | 2026-05-12 |
| 태그 | `release-v1.2.10` |
| 기준 commit | `3984be45ca5b292c4e0bef7482f87fdf74159e86` |
| GitHub Release | [JamIssue 1.2.10](https://github.com/STH-1-Class-One-Group/JamIssue/releases/tag/release-v1.2.10) |
| 비교 기준 | `1.2.9 / 6385c2172d17bb3e22794dd21619409ebef00acd` 이후 |

## 요약

1.2.10은 신규 사용자 기능 릴리즈가 아니라 `1.2.9` 이후의 리팩터링과 회귀 방지 작업을 하나로 묶은 정식 릴리즈입니다. 기존에 `1.2.10 후보`로 관리하던 TSK-004와 `1.2.11 후보`로 분리했던 TSK-005를 모두 `1.2.10`에 포함했습니다.

포함 범위는 아래입니다.

- Worker residual boundary hardening
- Architecture/interface-locality regression hardening
- Review collection/render allocation 최적화
- README, Wiki, release traceability 정리

## 사용자 관점 변화

- 화면 문구, API 응답, 로그인 흐름, 지도/리뷰/스탬프/알림 사용 흐름은 기존과 동일합니다.
- 내부 리팩터링으로 리뷰 목록과 마이페이지 리뷰 계산 경로에서 불필요한 상태 업데이트와 중간 배열 allocation을 줄였습니다.
- 사용자가 체감하는 기능 추가 릴리즈가 아니라, 운영 안정성과 유지보수성을 높이는 정식 리팩터링 릴리즈입니다.

## 운영/보안/품질 변화

- `services/festivals.ts`의 import/query/cache/response 책임을 `festival-domain` 하위 repository/mapper/import/cache/use-case로 분리했습니다.
- review/community/my mapper의 `any[]`, `Map<any, any>` row 계약을 domain-local 타입으로 대체했습니다.
- admin/stamp/notification/auth/review-interaction handler의 `env`, body, deps contract를 명시 타입으로 축소했습니다.
- `src/types/** -> src/api/**` 역방향 import와 root type barrel 회귀를 source-quality gate로 차단했습니다.
- Worker global `types.ts`에 domain row/service contract가 다시 들어가지 못하도록 gate를 추가했습니다.
- Worker tracked TypeScript의 one-line blob, 초장문 라인, statement-density 과밀 회귀를 차단했습니다.
- Naver map SDK `any`를 `src/components/naver-map` local contract 내부로 격리했습니다.
- review/stamp/notification persistence와 notification realtime broadcast를 repository/publisher 경계로 이동했습니다.
- `getKnownMyReviews`의 중간 배열 allocation을 제거하고, session user 필터링과 duplicate review precedence를 단위 테스트로 고정했습니다.

## 포함 PR / 커밋

| PR | Main merge SHA | 내용 |
| --- | --- | --- |
| [#278](https://github.com/STH-1-Class-One-Group/JamIssue/pull/278) | `c5f4f1e` | review collection 상태 업데이트 최적화 |
| [#279](https://github.com/STH-1-Class-One-Group/JamIssue/pull/279) | `5fddc64d0f8b8a1f94f3505d2fb911958aa49a35` | Worker residual boundary audit와 source-quality gate 기준선 |
| [#280](https://github.com/STH-1-Class-One-Group/JamIssue/pull/280) | `cb04022cd5fd091ddf0c61d56726f8eb1f818975` | festival service boundary split |
| [#281](https://github.com/STH-1-Class-One-Group/JamIssue/pull/281) | `9852b88aafb2fadac60b9d7152e3acf56462d50f` | Worker domain mapper row contract typing |
| [#282](https://github.com/STH-1-Class-One-Group/JamIssue/pull/282) | `1470968e80c0c63bfa4bbcce5024ee1e7580e314` | Worker service handler contract typing |
| [#283](https://github.com/STH-1-Class-One-Group/JamIssue/pull/283) | `a9338dc93e57dc61f008b5655b6604a30c98cde6` | Worker boundary traceability docs |
| [#284](https://github.com/STH-1-Class-One-Group/JamIssue/pull/284) | `b5d89b695f02c2e6018f50bd452576505e5d3525` | 1.2.10 후보 문구 정리 |
| [#293](https://github.com/STH-1-Class-One-Group/JamIssue/pull/293) | `7a9a08f71ed35efeccb52d790cd37af8700575da` | Architecture regression audit gates |
| [#294](https://github.com/STH-1-Class-One-Group/JamIssue/pull/294) | `fc6e8b81f02e1409202c6c03fc5d377fb5503abf` | Naver map SDK local contract |
| [#295](https://github.com/STH-1-Class-One-Group/JamIssue/pull/295) | `bbbc572f6fd6c6869d5ba2b810d82d452e458aad` | Worker review read persistence boundary |
| [#298](https://github.com/STH-1-Class-One-Group/JamIssue/pull/298) | `d8eff3e8d4ed26484f1735fbf4ee9ca3ef83fe4c` | Worker stamp persistence boundary |
| [#299](https://github.com/STH-1-Class-One-Group/JamIssue/pull/299) | `29b89092aeb6dd6dce07e4b09302edea8651564f` | Worker notification persistence and realtime publisher boundary |
| [#300](https://github.com/STH-1-Class-One-Group/JamIssue/pull/300) | `35f4152f5d638a9ebcb5db1836eb04e45c2d5088` | Architecture regression traceability docs |
| [#301](https://github.com/STH-1-Class-One-Group/JamIssue/pull/301) | `3984be45ca5b292c4e0bef7482f87fdf74159e86` | `getKnownMyReviews` intermediate allocation 제거와 회귀 테스트 |

## 검증 근거

최종 기준 commit `3984be45ca5b292c4e0bef7482f87fdf74159e86` 기준:

- main CI: [25714942439](https://github.com/STH-1-Class-One-Group/JamIssue/actions/runs/25714942439)
- production-smoke: [25714942430](https://github.com/STH-1-Class-One-Group/JamIssue/actions/runs/25714942430)
- CodeQL: [25714941975](https://github.com/STH-1-Class-One-Group/JamIssue/actions/runs/25714941975)
- Code Quality CodeQL: [25714942006](https://github.com/STH-1-Class-One-Group/JamIssue/actions/runs/25714942006)
- 열린 PR: 0
- 열린 이슈: 0
- Dependabot open alert: 0
- Code scanning open alert: 0

각 구현 PR에서 공통으로 확인한 로컬 검증:

- `npm.cmd run check:numeric-literals`
- `npm.cmd run lint`
- `npm.cmd run typecheck`
- `npm.cmd run test:unit`
- `npm.cmd run build`
- `git diff --check`
- UTF-8 integrity check

## 제외 범위

- 신규 사용자 기능 추가 없음
- API path/response shape 변경 없음
- DB schema 변경 없음
- OAuth provider 성공 경로 변경 없음
- 사용자-facing copy 변경 없음
- FastAPI `repository_normalized.py` 잔여 정리 제외
- 브라우저 수준 E2E smoke 확장 제외
- Node.js 20 GitHub Actions deprecation warning 정리 제외

## 관련 문서

- [릴리즈 노트 인덱스](Release-Notes)
- [리팩터 로드맵](Refactor-Roadmap)
- [배포 런북](Deploy-Runbook)
- [개발 가이드](Development-Guide)
- [API 호환성 정책](API-Compatibility-Policy)
