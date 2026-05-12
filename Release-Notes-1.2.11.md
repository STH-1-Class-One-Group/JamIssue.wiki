# JamIssue 1.2.11

## 릴리즈 메타

| 항목 | 값 |
| --- | --- |
| 상태 | 후보 |
| 릴리즈 날짜 | 미정 |
| 태그 | 미발행 |
| 기준 commit | `35f4152f5d638a9ebcb5db1836eb04e45c2d5088` |
| GitHub Release | 미발행 |
| 비교 기준 | `1.2.10 / a9338dc93e57dc61f008b5655b6604a30c98cde6` 이후 |
| 후보 사유 | 아키텍처 및 interface-locality 회귀 방지 gate 보강 |

## 요약

1.2.11 후보는 신규 기능 릴리즈가 아니라 TSK-004 이후 정리한 Worker-first backend 경계가 다시 무너지지 않도록 회귀 방지층을 보강한 리팩터링 후보입니다.

핵심은 다음 네 가지입니다.

- frontend type import 방향 회귀 차단
- Worker source readability와 central type barrel 회귀 차단
- Naver map SDK `any` local contract 격리
- review/stamp/notification persistence를 repository/publisher 경계로 고정

## 사용자 관점 변화

- 새 화면, 새 버튼, 새 사용 흐름은 없습니다.
- 지도, 리뷰, 커뮤니티, 알림, 스탬프, OAuth 사용 흐름은 기존과 동일하게 유지했습니다.
- 사용자-facing copy, API path, response shape, DB schema, Kakao/Naver OAuth 성공 경로는 변경하지 않았습니다.
- 이번 후보는 사용자 기능 변경이 아니라 운영 백엔드와 프론트 타입 경계가 이전 구조로 회귀하지 않도록 막는 내부 품질 보강입니다.

## 운영/보안/품질 변화

- `src/types/** -> src/api/**` 역방향 import를 source-quality gate로 차단했습니다.
- `src/components/**`, `src/hooks/**`의 root `src/types.ts` barrel import 회귀를 차단했습니다.
- Worker tracked TS 파일의 one-line blob, 초장문 라인, statement-density 과밀 회귀를 차단했습니다.
- Naver map SDK 타입을 `src/components/naver-map` local contract로 격리하고 SDK `any` count를 0으로 고정했습니다.
- `services/reviews.ts`의 read persistence를 `review-domain/read-repository.ts`로 이동했습니다.
- `services/stamps.ts`의 `user_stamp` / `travel_session` persistence를 `stamp-domain/repository.ts`로 이동했습니다.
- `services/notifications.ts`의 `user_notification` persistence를 `notification-domain/repository.ts`로 이동했습니다.
- notification realtime broadcast를 `notification-domain/publisher.ts`로 격리했습니다.
- Dependabot open alert와 Code scanning open alert는 최신 구현 기준 0건입니다.

## 포함 PR / 커밋

| Issue | PR | 내용 | Main merge SHA |
| --- | --- | --- | --- |
| [#287](https://github.com/STH-1-Class-One-Group/JamIssue/issues/287) | [#293](https://github.com/STH-1-Class-One-Group/JamIssue/pull/293) | architecture regression baseline과 source-quality gate 기준선 | `7a9a08f71ed35efeccb52d790cd37af8700575da` |
| [#288](https://github.com/STH-1-Class-One-Group/JamIssue/issues/288) | [#293](https://github.com/STH-1-Class-One-Group/JamIssue/pull/293) | frontend import direction과 root type barrel 회귀 차단 | `7a9a08f71ed35efeccb52d790cd37af8700575da` |
| [#289](https://github.com/STH-1-Class-One-Group/JamIssue/issues/289) | [#295](https://github.com/STH-1-Class-One-Group/JamIssue/pull/295) | review read persistence boundary | `bbbc572f6fd6c6869d5ba2b810d82d452e458aad` |
| [#290](https://github.com/STH-1-Class-One-Group/JamIssue/issues/290) | [#293](https://github.com/STH-1-Class-One-Group/JamIssue/pull/293) | Worker source readability gate | `7a9a08f71ed35efeccb52d790cd37af8700575da` |
| [#291](https://github.com/STH-1-Class-One-Group/JamIssue/issues/291) | [#294](https://github.com/STH-1-Class-One-Group/JamIssue/pull/294) | Naver map SDK local contract | `fc6e8b81f02e1409202c6c03fc5d377fb5503abf` |
| [#292](https://github.com/STH-1-Class-One-Group/JamIssue/issues/292) | [#300](https://github.com/STH-1-Class-One-Group/JamIssue/pull/300) | Wiki, release candidate, docs traceability | `35f4152f5d638a9ebcb5db1836eb04e45c2d5088` |
| [#296](https://github.com/STH-1-Class-One-Group/JamIssue/issues/296) | [#298](https://github.com/STH-1-Class-One-Group/JamIssue/pull/298) | stamp persistence boundary | `d8eff3e8d4ed26484f1735fbf4ee9ca3ef83fe4c` |
| [#297](https://github.com/STH-1-Class-One-Group/JamIssue/issues/297) | [#299](https://github.com/STH-1-Class-One-Group/JamIssue/pull/299) | notification persistence and realtime publisher boundary | `29b89092aeb6dd6dce07e4b09302edea8651564f` |

## 검증 근거

최신 후보 SHA `35f4152f5d638a9ebcb5db1836eb04e45c2d5088` 기준:

- main CI: [25714238159](https://github.com/STH-1-Class-One-Group/JamIssue/actions/runs/25714238159)
- production-smoke: [25714238174](https://github.com/STH-1-Class-One-Group/JamIssue/actions/runs/25714238174)
- CodeQL: [25714237560](https://github.com/STH-1-Class-One-Group/JamIssue/actions/runs/25714237560)
- Code Quality CodeQL: [25714237446](https://github.com/STH-1-Class-One-Group/JamIssue/actions/runs/25714237446)
- Dependabot open alert: 0건
- Code scanning open alert: 0건

각 구현 PR에서 확인한 로컬 검증:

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
- Node.js 20 GitHub Actions deprecation warning 정리 제외

## 관련 문서

- [릴리즈 노트 인덱스](Release-Notes)
- [리팩터 로드맵](Refactor-Roadmap)
- [개발 가이드](Development-Guide)
- [API 호환성 정책](API-Compatibility-Policy)
- [배포 런북](Deploy-Runbook)
