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
| Front Controller | Worker routing | route dispatch를 중앙화 |
| Composition Root | Worker index | 서비스 의존성 조립 |
| Repository | FastAPI, Worker 개선 목표 | 데이터 접근 책임 분리 |
| Mapper / DTO Assembler | base data, API response | row를 클라이언트 DTO로 변환 |
| Coordinator | React hooks | 화면 상태와 action 조합 |

## 현재 리팩터 목표

Worker 내부를 다음 구조에 가깝게 정리합니다.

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
