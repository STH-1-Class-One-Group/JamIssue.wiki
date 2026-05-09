# 릴리즈 노트

JamIssue 릴리즈는 이전 릴리즈 기준 commit과 현재 `main` 기준 commit을 비교해 작성합니다.
이전 릴리즈와 중복되는 항목은 제외하고, 사용자 경험과 운영 안정성에 실제 영향이 있는 변경만 기록합니다.

## 1.2.8 후보

기준 비교:

- 이전 기준: `1.2.7` / `c6e1db0f36baeb7232c475ba35639a29133a12e9`
- 현재 기준: `main` / `3da0fdd7bf9aafadd0aeaa5300169ddab7036fd3`
- 비교 범위: `c6e1db0..origin/main`

### 요약

`1.2.8` 후보는 `1.2.7` 이후 남은 렌더링 낭비를 더 줄이고, production secret 검증을 강화하며, 운영 기준 백엔드인 Worker를 SOLID “우수” 수준에 가깝게 정리한 안정화 릴리즈입니다.

### 변경 사항

- ReviewList의 active 상태 전달을 boolean flag 중심으로 바꿔 대량 리스트에서 불필요한 item re-render를 줄였습니다.
- route preview place lookup을 인덱스 기반으로 정리해 코스/경로 미리보기 계산 비용을 줄였습니다.
- production/staging 환경에서 session/JWT secret을 명시적으로 요구하도록 검증을 보강했습니다.
- `filterPlacesByCategory`, route preview place semantics, render stability 회귀 테스트를 추가했습니다.
- Worker runtime contract를 `WorkerEnv`, session user, route runtime, Supabase request/row 타입 중심으로 정리했습니다.
- `/api/bootstrap`, `/api/map-bootstrap`, `/api/courses/curated` read-model을 repository, mapper, assembler로 분리했습니다.
- review/comment/like/notification 흐름을 repository, mapper, service-use-case 경계로 분리했습니다.
- my/community/admin 흐름을 owner scope, public route flow, admin guard 기준으로 분리했습니다.
- `routing.ts`를 dispatch 전용으로 줄이고, route registry, route handler, fallback proxy를 별도 모듈로 분리했습니다.
- Worker tracked-source one-line blob 방지, route boundary, response shape, owner/403/security 회귀 테스트를 보강했습니다.

### 포함된 PR

- [#214 Optimize review list re-renders](https://github.com/STH-1-Class-One-Group/JamIssue/pull/214)
- [#217 Review list performance follow-up](https://github.com/STH-1-Class-One-Group/JamIssue/pull/217)
- [#218 Production secret validation](https://github.com/STH-1-Class-One-Group/JamIssue/pull/218)
- [#219 Filter places test coverage](https://github.com/STH-1-Class-One-Group/JamIssue/pull/219)
- [#220 Optimize place lookup](https://github.com/STH-1-Class-One-Group/JamIssue/pull/220)
- [#224 Worker baseline refactor gate](https://github.com/STH-1-Class-One-Group/JamIssue/pull/224)
- [#225 Worker contract boundaries](https://github.com/STH-1-Class-One-Group/JamIssue/pull/225)
- [#226 Worker base data read-model split](https://github.com/STH-1-Class-One-Group/JamIssue/pull/226)
- [#227 Worker review domain service split](https://github.com/STH-1-Class-One-Group/JamIssue/pull/227)
- [#228 Worker account/community/admin boundaries](https://github.com/STH-1-Class-One-Group/JamIssue/pull/228)
- [#229 Worker routing runtime cleanup](https://github.com/STH-1-Class-One-Group/JamIssue/pull/229)
- [#230 Worker docs and release traceability](https://github.com/STH-1-Class-One-Group/JamIssue/pull/230)

### 검증

- Frontend checks passed
- Backend checks passed
- Worker validation passed
- CodeQL checks passed
- UTF-8 integrity check passed
- Worker tracked-source quality gate passed

### 제외 범위

- 사용자-facing copy 변경 없음
- 외부 API path/response shape 변경 없음
- DB schema 변경 없음
- Kakao/Naver REST OAuth 성공 경로 변경 없음
- `1.2.7`에 포함된 PR #207~#213은 이번 릴리즈 노트 범위에서 제외

## 1.2.7

기준 비교:

- 이전 기준: `1.2.6` / `4da3cdba9243528d812af45f5198497be9700f5c`
- 현재 기준: `main` / `c6e1db0f36baeb7232c475ba35639a29133a12e9`
- 비교 범위: `4da3cdb..origin/main`

### 요약

`1.2.7`은 `1.2.6` 대비 피드, 코스, 마이페이지 리뷰 편집 화면의 불필요한 렌더링을 줄이고, 리뷰 상태 갱신 및 네이버 로그인 콜백 구조를 정리한 성능/유지보수 패치입니다.

### 변경 사항

- 피드 리뷰 카드의 불필요한 재렌더를 줄였습니다.
- 피드 화면의 callback/object props 안정성을 개선해 `React.memo` 경계가 실제로 동작하도록 정리했습니다.
- 코스/커뮤니티 경로 카드의 stable props 경계를 보강했습니다.
- 마이페이지 내 피드 수정 중 입력 중인 카드 외의 다른 리뷰 카드가 함께 재렌더되는 문제를 줄였습니다.
- 리뷰 수정/좋아요 반영 시 컬렉션 갱신 로직을 더 효율적으로 개선했습니다.
- 네이버 로그인 콜백 파라미터를 구조화해 백엔드 auth route/service 유지보수성을 높였습니다.
- `useEventCallback` 계약 테스트와 render-skip 회귀 테스트를 추가했습니다.

### 포함된 PR

- [#207 Optimize ReviewListItem to prevent unnecessary re-renders](https://github.com/STH-1-Class-One-Group/JamIssue/pull/207)
- [#208 Refactor Naver login callback to use structured query parameters](https://github.com/STH-1-Class-One-Group/JamIssue/pull/208)
- [#209 Optimize and stabilize review patch updates in useReviewCollectionState](https://github.com/STH-1-Class-One-Group/JamIssue/pull/209)
- [#210 Preserve React.memo in feed review list](https://github.com/STH-1-Class-One-Group/JamIssue/pull/210)
- [#212 Refactor render prop stability](https://github.com/STH-1-Class-One-Group/JamIssue/pull/212)
- [#213 Memoize MyFeedReviewCard to prevent list-wide re-renders on keystrokes](https://github.com/STH-1-Class-One-Group/JamIssue/pull/213)

### 검증

- Frontend checks passed
- Backend checks passed
- CodeQL checks passed
- Worker validation passed
- `deploy-worker`는 PR 조건상 skipped

### 제외 범위

- 사용자-facing copy 변경 없음
- 외부 API shape 변경 없음
- DB schema 변경 없음
- `1.2.6` 이전 변경인 PR #198은 이번 릴리즈 노트 범위에서 제외

## 관련 문서

- [개발 가이드](Development-Guide)
- [배포 런북](Deploy-Runbook)
- [리팩터 로드맵](Refactor-Roadmap)
- [API 호환성 정책](API-Compatibility-Policy)
