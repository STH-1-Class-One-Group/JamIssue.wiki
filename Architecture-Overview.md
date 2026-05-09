# 아키텍처 개요

## 결론

JamIssue는 Worker-first BFF + 모듈형 모놀리식 + React Coordinator 패턴에 가깝습니다.

MSA가 아니라, 웹/앱이 보기 좋은 API 응답을 Worker가 조립해서 내려주는 구조입니다.

## 운영 흐름

```mermaid
flowchart LR
    A["React 웹앱"] --> B["Cloudflare Pages"]
    B --> C["Cloudflare Worker API"]
    C --> D["Supabase REST"]
    C --> E["Supabase Storage"]
    C --> F["Kakao/Naver OAuth"]
```

## Backend 기준

운영 기준 백엔드는 Cloudflare Worker입니다.

역할:

- API 라우팅
- 인증/session 처리
- Supabase REST 호출
- 프론트가 바로 소비할 DTO 조립
- OAuth provider adapter 역할

FastAPI는 완전히 폐기된 것이 아니라 local/fallback/legacy origin 성격으로 남아 있습니다.

FastAPI 구조:

```mermaid
flowchart TD
    A["Router"] --> B["Service"]
    B --> C["Repository"]
    C --> D["DB Model"]
```

## Frontend 기준

프론트는 단순 view가 아니라 SPA client입니다.

```mermaid
flowchart TD
    A["App.tsx"] --> B["Coordinator hooks"]
    B --> C["State / loaders / actions"]
    C --> D["API client / stores"]
    B --> E["Stage view components"]
    E --> F["Leaf components"]
```

주요 패턴:

- `useAppShellCoordinator`가 상태, 서비스, action, effect를 조합합니다.
- stage props hook이 화면 컴포넌트에 필요한 props만 전달합니다.
- 화면 컴포넌트는 데이터 fetch보다 렌더링 책임에 집중합니다.

## 적용된 패턴

| 패턴 | 적용 위치 | 설명 |
| --- | --- | --- |
| BFF | Worker API | 화면과 앱이 쓰기 좋은 응답을 조립 |
| Front Controller | `runtime/routing.ts` | route dispatch를 중앙화 |
| Composition Root | Worker index | 서비스 의존성 조립 |
| Repository | Worker domain repositories, FastAPI | 데이터 접근 책임 분리 |
| Mapper / DTO Assembler | base data, review, my/community | row를 클라이언트 DTO로 변환 |
| Coordinator | React hooks | 화면 상태와 action 조합 |

## 현재 Worker 내부 구조

Worker 내부는 다음 구조에 가깝게 정리되어 있습니다.

```text
request
-> routing
-> use case / service
-> repository or external adapter
-> mapper / DTO assembler
-> response
```

## 관련 문서

- [API 호환성 정책](API-Compatibility-Policy)
- [인증과 계정](Auth-and-Identity)
- [리팩터 로드맵](Refactor-Roadmap)
- [Refactor Agent Handoff](Refactor-Agent-Handoff)

## 상세 책임 분리

### Worker routing

해야 할 것:

- HTTP method와 path match
- route handler 호출
- 공통 dependency 전달
- 404/405 처리

하지 말아야 할 것:

- DB row 조립
- OAuth token exchange 직접 수행
- 복잡한 DTO mapping
- 권한 로직을 route match와 섞기

### Composition root

해야 할 것:

- 환경 변수 읽기
- adapter/service 생성
- router에 dependency 전달

하지 말아야 할 것:

- request-specific business logic
- response DTO 생성
- Supabase query 세부 로직

### Service / use case

해야 할 것:

- 사용자 action의 business rule 적용
- owner/admin permission 확인
- repository 호출 순서 결정
- domain error 처리

하지 말아야 할 것:

- raw Supabase URL 조립
- response field mapping 전부 담당
- provider별 HTTP 요청 세부 구현

### Repository / adapter

해야 할 것:

- Supabase REST 호출
- Storage 호출
- OAuth provider HTTP 요청
- 외부 response parsing

하지 말아야 할 것:

- 사용자 화면 DTO 판단
- route-level status 결정
- UI 문구 생성

### Mapper / DTO assembler

해야 할 것:

- DB row를 API response shape로 변환
- nullable/default 처리
- web/app 호환 field 유지

하지 말아야 할 것:

- DB 호출
- 권한 검증
- provider token 교환

## SOLID 상세 평가

| 원칙 | 현재 판단 | 근거 |
| --- | --- | --- |
| SRP | 우수 | route dispatch, route registry, proxy, read-model, domain repository가 분리됨 |
| OCP | 양호~우수 | route 추가는 registry 중심, read-model/domain 변경은 mapper/repository 추가 중심 |
| LSP | 양호 | `RouteRuntime`, `WorkerEnv`, row/request 타입으로 runtime contract가 명시됨 |
| ISP | 양호 | frontend props와 Worker runtime/service dependency가 이전보다 좁아짐 |
| DIP | 양호~우수 | Worker service가 Supabase REST 직접 호출 대신 domain repository를 통하도록 개선됨 |

## 앱 전환 관점

앱 레포가 별도로 생겨도 공통 backend는 이 저장소가 소유합니다.

따라서:

- API path 유지
- response shape 유지
- 인증/session 계약 문서화
- provider-side contract test 유지
- 운영 데이터 품질 유지

## 리팩터 중 금지되는 아키텍처 변경

- MSA 전환
- DB schema 변경
- OAuth 방식 교체
- API response shape 변경
- 사용자-facing copy 변경
- 관리자 도메인 임의 확정

## 아키텍처 완료 근거

- routing, composition, service, adapter, mapper의 책임이 파일/모듈 수준에서 분리됨
- `any` 사용이 external boundary로 격리됨
- Supabase REST 호출 위치가 제한됨
- API compatibility test 또는 response shape 검증 존재
- CodeQL/Security/Quality finding이 새로 생기지 않음
