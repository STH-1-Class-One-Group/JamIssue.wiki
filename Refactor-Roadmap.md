# 리팩터 로드맵

## 현재 판단

JamIssue는 기능 구현이 가능한 상태를 넘어, 운영 백엔드를 장기적으로 안전하게 유지할 수 있는 구조가 필요합니다.

현재 구조는 Worker-first BFF + 모듈형 모놀리식입니다. #200~#206을 통해 Worker 내부 책임 경계는 route, service/use-case, repository/adapter, mapper/assembler 기준으로 분리됐고, #238~#245에서는 레포 전역 하드코딩 수치/좌표 Config hardening을 진행합니다.

## 해결하려는 문제

| 문제 | 영향 |
| --- | --- |
| Worker service 내부 책임 혼합 | #202~#205에서 route, read-model, review, my/community/admin 경계 분리 |
| Supabase REST 직접 호출 분산 | #203~#204에서 domain repository로 제한 |
| 느슨한 타입 | #201에서 Worker runtime contract 확장 |
| 완료 근거 없는 작업 진행 | #200~#206 parent/sub-issue/PR/SHA/CI 추적 방식으로 고정 |

## 현재 리팩터 Epic

부모 이슈:

- [#199 Epic: Worker-first backend SOLID hardening](https://github.com/STH-1-Class-One-Group/JamIssue/issues/199)

서브 이슈:

| 이슈 | 상태 | PR | Main merge SHA |
| --- | --- | --- | --- |
| [#200 Baseline audit and refactor gate](https://github.com/STH-1-Class-One-Group/JamIssue/issues/200) | 완료 | [#224](https://github.com/STH-1-Class-One-Group/JamIssue/pull/224) | `64bd982e1ca8880d81ff3e9608a77ab8f9ce06c3` |
| [#201 Worker contracts and dependency boundaries](https://github.com/STH-1-Class-One-Group/JamIssue/issues/201) | 완료 | [#225](https://github.com/STH-1-Class-One-Group/JamIssue/pull/225) | `4583b15985f832790e3399306f7ba2f7f4ac24a3` |
| [#202 Base data read-model split](https://github.com/STH-1-Class-One-Group/JamIssue/issues/202) | 완료 | [#226](https://github.com/STH-1-Class-One-Group/JamIssue/pull/226) | `cdf774a4ec1ea39f332e9c8a3f0fe085c05e5bcc` |
| [#203 Review domain service split](https://github.com/STH-1-Class-One-Group/JamIssue/issues/203) | 완료 | [#227](https://github.com/STH-1-Class-One-Group/JamIssue/pull/227) | `93d13f7ab58908727c291028486bd6b7159a26e7` |
| [#204 My/community/admin service boundaries](https://github.com/STH-1-Class-One-Group/JamIssue/issues/204) | 완료 | [#228](https://github.com/STH-1-Class-One-Group/JamIssue/pull/228) | `21dd8d58ac51ea3a980018e68261e493a47d7264` |
| [#205 Routing runtime cleanup](https://github.com/STH-1-Class-One-Group/JamIssue/issues/205) | 완료 | [#229](https://github.com/STH-1-Class-One-Group/JamIssue/pull/229) | `3da0fdd7bf9aafadd0aeaa5300169ddab7036fd3` |
| [#206 Docs and release traceability](https://github.com/STH-1-Class-One-Group/JamIssue/issues/206) | 완료 | [#230](https://github.com/STH-1-Class-One-Group/JamIssue/pull/230) | `0507f773dcd0fd97b1df74b675abaaf4a6c9501c` |

## 브랜치 규칙

부모 이슈는 구현 브랜치가 아닙니다. 각 서브 이슈는 `main` 최신 기준에서 별도 목적형 브랜치를 만듭니다.

| 이슈 | 브랜치 |
| --- | --- |
| #200 | `worker-baseline-refactor-gate` |
| #201 | `worker-contract-boundaries` |
| #202 | `worker-base-data-read-model` |
| #203 | `worker-review-domain-service` |
| #204 | `worker-account-community-admin-boundaries` |
| #205 | `worker-routing-runtime-cleanup` |
| #206 | `worker-docs-release-traceability` |

브랜치명에는 이슈 번호를 넣지 않습니다. 이슈 연결은 PR 본문의 `Closes #서브이슈번호`, 부모 이슈 체크리스트, merge SHA, 릴리즈 근거로 남깁니다.

## 작업 순서

1. 기준선 기록
2. Worker 타입/의존성 계약 정리
3. base data read-model 분리
4. review/comment/notification domain 분리
5. my/community/admin service boundary 정리
6. routing runtime과 composition root 정리
7. 문서/릴리즈/검증 근거 연결

## 완료 기준

- [x] #200~#205가 근거와 함께 닫힘
- [x] #200~#205 PR이 `main`에 머지됨
- [x] Worker route, service/use-case, repository/adapter, mapper 책임 분리
- [x] Supabase REST 호출 경계 정리
- [x] Kakao/Naver OAuth 성공 경로 유지
- [x] API path/response shape 유지
- [x] 사용자-facing copy 유지
- [x] CI, CodeQL, UTF-8, typecheck, unit test 통과
- [x] #206 문서 PR merge와 최종 parent issue close

## 현재 Config Hardening Epic

부모 이슈:

- [#238 Epic: 레포 전역 하드코딩 수치와 좌표 Config 분리](https://github.com/STH-1-Class-One-Group/JamIssue/issues/238)

서브 이슈:

| 이슈 | 상태 | PR | Main merge SHA |
| --- | --- | --- | --- |
| [#239 하드코딩 수치 audit와 품질 게이트 기준선](https://github.com/STH-1-Class-One-Group/JamIssue/issues/239) | 완료 | [#246](https://github.com/STH-1-Class-One-Group/JamIssue/pull/246) | `e70ded4f21bd8f2e9a7fa0644d699e626c9a9897` |
| [#240 지도/좌표/마커 Config 분리](https://github.com/STH-1-Class-One-Group/JamIssue/issues/240) | 완료 | [#247](https://github.com/STH-1-Class-One-Group/JamIssue/pull/247), [#248](https://github.com/STH-1-Class-One-Group/JamIssue/pull/248) | `141f27d1803e499dc74c49bccff2c272074aae1e`, `2597f982e1bff0ece06e98020f8cd624472721e4` |
| [#241 UI/layout token 분리](https://github.com/STH-1-Class-One-Group/JamIssue/issues/241) | 완료 | [#249](https://github.com/STH-1-Class-One-Group/JamIssue/pull/249) | `1e87b79d113e0376345b5985440f8496982b240b` |
| [#242 Frontend runtime limit Config 분리](https://github.com/STH-1-Class-One-Group/JamIssue/issues/242) | 완료 | [#250](https://github.com/STH-1-Class-One-Group/JamIssue/pull/250) | `a20928a7ed64dd88fd91c3b6b9eb85781c1c15be` |
| [#243 Worker runtime Config 분리](https://github.com/STH-1-Class-One-Group/JamIssue/issues/243) | 완료 | [#251](https://github.com/STH-1-Class-One-Group/JamIssue/pull/251) | `3bcbbc4fd9e28d3b70f4899461e95dafbb7eb9e4` |
| [#244 FastAPI runtime Config 검토](https://github.com/STH-1-Class-One-Group/JamIssue/issues/244) | 완료 | [#252](https://github.com/STH-1-Class-One-Group/JamIssue/pull/252) | `08bfdcfa9071b69bf84e33828b27f608529ea2b7` |
| [#245 문서와 릴리즈 추적성 정리](https://github.com/STH-1-Class-One-Group/JamIssue/issues/245) | 완료 | [#253](https://github.com/STH-1-Class-One-Group/JamIssue/pull/253) | `8d9065ab70e3dd61f6b01eaab30f1ed1a5c8a2e9` |

목표:

- 의미 있는 numeric literal을 owner-specific config class 또는 CSS token으로 이동합니다.
- 새 production numeric literal은 allowlist 또는 config로 분류하지 않으면 `npm run check:numeric-literals`에서 실패하도록 유지합니다.
- 사용자-facing copy, API path/response shape, DB schema, Kakao/Naver OAuth 성공 경로는 변경하지 않습니다.

완료 기준:

- [x] #239~#244가 근거와 함께 닫힘
- [x] config class와 token layer가 frontend, Worker, FastAPI 기준으로 분리됨
- [x] numeric literal quality gate 추가
- [x] #245 문서 PR merge와 최종 parent issue close

## 관련 문서

- [Refactor Agent Handoff](Refactor-Agent-Handoff)
- [Agent Plan Template](Agent-Plan-Template)
- [GitHub 라벨 컨벤션](GitHub-Label-Convention)

## 상세 계획: #200 Baseline audit

목적:

- 리팩터 전 기준선을 숫자로 고정합니다.
- 이후 작업이 실제 개선인지 판단할 수 있게 합니다.

기록할 것:

- Worker 파일별 `any` 사용 위치
- Supabase REST 직접 호출 위치
- route handler별 책임 혼합 지점
- mapper와 service가 섞인 함수
- 테스트가 부족한 domain

완료 근거:

- 기준선 표
- 금지 변경 목록
- 다음 sub-issue별 작업 범위 매핑

## 상세 계획: #201 Worker contracts

목적:

- Worker runtime과 external adapter 경계를 명확히 합니다.

예상 타입:

- `WorkerEnv`
- `WorkerSessionUser`
- `SupabaseRequestOptions`
- provider config type
- route dependency type

완료 근거:

- typecheck 통과
- 불가피한 `any` 격리 위치 기록
- API response shape 유지

## 상세 계획: #202 Base data read-model

목적:

- bootstrap/map-bootstrap의 조회, 조립, mapping 책임을 분리합니다.

분리 후보:

- base data repository
- place mapper
- event mapper
- route mapper
- bootstrap assembler

완료 근거:

- 기존 프론트 응답 shape 유지
- unit test 또는 snapshot성 검증
- 지도 화면 smoke 영향 없음

## 상세 계획: #203 Review domain

목적:

- 리뷰, 댓글, 알림 흐름의 권한/저장소/mapper 책임을 분리합니다.

분리 후보:

- review service
- comment service
- notification service
- owner permission helper
- review/comment mapper

완료 근거:

- owner check 유지
- admin/403 회귀 테스트
- 알림 생성 흐름 유지

## 상세 계획: #204 My/community/admin

목적:

- 사용자 개인 데이터와 공개 커뮤니티 데이터, 운영자성 API를 분리합니다.

확인할 것:

- 일반 사용자 접근 불가 경로
- my page owner scope
- community route public scope
- admin guard
- public import token

완료 근거:

- anonymous/protected/admin 테스트
- Supabase 직접 호출 위치 제한
- response shape 유지

## 상세 계획: #205 Routing runtime

목적:

- `index.ts`와 `routing.ts`를 각각 composition root와 dispatch 계층으로 제한합니다.

완료 기준:

- `index.ts`는 dependency 조립 중심
- `routing.ts`는 route match 중심
- route handler는 use case 호출 중심
- OAuth/session/security 회귀 테스트 통과

## 상세 계획: #206 Docs and traceability

목적:

- 작업 결과를 release note, wiki, issue, PR에 연결합니다.

완료 근거:

- #199 parent issue 체크리스트 완료
- sub-issue별 PR 링크 기록
- main merge commit SHA 기록
- CI 링크 기록
- release note에 중복 없이 정리
- `1.2.8` 후보 릴리즈 노트 작성

## 리팩터 중단 조건

아래 상황이면 구현을 멈추고 범위를 재확인합니다.

- API response shape 변경 필요
- DB schema 변경 필요
- OAuth 성공 경로 변경 필요
- 사용자-facing copy 변경 필요
- 관리자 도메인 정책 결정 필요
- 테스트가 없는 상태에서 대규모 이동 필요
- 이슈에 없는 작업이 발견됨

## 완료 후 평가

리팩터 완료 후 아래 질문에 답해야 합니다.

- SOLID 평가가 “양호~우수 사이”에서 “우수”로 올라갔는가? 현재 판단: Worker 핵심 경계 기준 우수.
- Worker 운영 backend가 앱 레포에서도 신뢰 가능한 API provider가 되었는가? 현재 판단: response shape 회귀 테스트와 API 호환성 정책으로 보강됨.
- 다른 agent가 #199와 wiki만 보고 후속 작업을 이어갈 수 있는가? 현재 판단: parent/sub-issue/PR/SHA/CI 링크로 가능.
- CodeQL/Security/Quality finding이 새로 생기지 않았는가? #200~#205 PR 기준 통과.
- 문서와 release note가 실제 변경과 맞는가? #206에서 최종 확인.
