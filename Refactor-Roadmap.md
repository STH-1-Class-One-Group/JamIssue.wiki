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
- `refactor -> main` PR 머지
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
