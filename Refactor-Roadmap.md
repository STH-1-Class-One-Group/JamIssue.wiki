# 리팩터 로드맵

## 현재 판단

JamIssue는 기능 구현이 가능한 상태를 넘어, 운영 백엔드를 장기적으로 안전하게 유지할 수 있는 구조가 필요합니다.

현재 구조는 Worker-first BFF + 모듈형 모놀리식입니다. 큰 방향은 맞지만 Worker 내부 일부 책임이 아직 섞여 있어 SOLID “우수” 수준이라고 단정하기에는 부족합니다.

## 해결하려는 문제

| 문제 | 영향 |
| --- | --- |
| Worker service 내부 책임 혼합 | 리뷰와 테스트가 어려워짐 |
| Supabase REST 직접 호출 분산 | 의존성 경계가 약해짐 |
| 느슨한 타입 | API 호환성과 권한 안정성 검증이 어려워짐 |
| 완료 근거 없는 작업 진행 | 다른 agent가 맥락 없이 이어받기 어려움 |

## 현재 리팩터 Epic

부모 이슈:

- [#199 Epic: Worker-first backend SOLID hardening](https://github.com/STH-1-Class-One-Group/JamIssue/issues/199)

서브 이슈:

- [#200 Baseline audit and refactor gate](https://github.com/STH-1-Class-One-Group/JamIssue/issues/200)
- [#201 Worker contracts and dependency boundaries](https://github.com/STH-1-Class-One-Group/JamIssue/issues/201)
- [#202 Base data read-model split](https://github.com/STH-1-Class-One-Group/JamIssue/issues/202)
- [#203 Review domain service split](https://github.com/STH-1-Class-One-Group/JamIssue/issues/203)
- [#204 My/community/admin service boundaries](https://github.com/STH-1-Class-One-Group/JamIssue/issues/204)
- [#205 Routing runtime cleanup](https://github.com/STH-1-Class-One-Group/JamIssue/issues/205)
- [#206 Docs and release traceability](https://github.com/STH-1-Class-One-Group/JamIssue/issues/206)

## 작업 순서

1. 기준선 기록
2. Worker 타입/의존성 계약 정리
3. base data read-model 분리
4. review/comment/notification domain 분리
5. my/community/admin service boundary 정리
6. routing runtime과 composition root 정리
7. 문서/릴리즈/검증 근거 연결

## 완료 기준

- 모든 서브 이슈가 근거와 함께 닫힘
- `worker-backend-solid-hardening -> main` PR 머지
- Worker route, service/use-case, repository/adapter, mapper 책임 분리
- Supabase REST 호출 경계 정리
- Kakao/Naver OAuth 성공 경로 유지
- API path/response shape 유지
- 사용자-facing copy 유지
- CI, CodeQL, UTF-8, typecheck, unit test 통과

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

- SOLID 평가가 “양호~우수 사이”에서 “우수”로 올라갔는가?
- Worker 운영 backend가 앱 레포에서도 신뢰 가능한 API provider가 되었는가?
- 다른 agent가 #199와 wiki만 보고 후속 작업을 이어갈 수 있는가?
- CodeQL/Security/Quality finding이 새로 생기지 않았는가?
- 문서와 release note가 실제 변경과 맞는가?
