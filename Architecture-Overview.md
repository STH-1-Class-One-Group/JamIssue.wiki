# Architecture Overview

## 시스템 계층 개요

```mermaid
flowchart LR
    A["React UI"] --> B["Coordinator hooks"]
    B --> C["API client / stores"]
    C --> D["FastAPI routers"]
    D --> E["Services"]
    E --> F["Repositories"]
    F --> G["SQLAlchemy / Supabase / storage"]
```

JamIssue는 프론트와 백엔드 모두 계층화된 구조를 유지하면서, 상위 orchestration과 하위 데이터 접근 경계를 분리하는 방향으로 유지보수하고 있습니다.

## 백엔드 구조

- `routers/`: API 엔드포인트 진입점
- `services/`: 비즈니스 로직
- `repositories/`: 데이터 접근
- `repository_support*`: 공통 helper
- `config*`: 설정 및 환경 파싱
- `storage*`: 저장소 관련 로직

### 백엔드 계층 다이어그램

```mermaid
flowchart TD
    A["APIRouter"] --> B["Service layer"]
    B --> C["Repository facade"]
    C --> D["Repository modules"]
    D --> E["SQLAlchemy Session"]
    D --> F["External storage"]
```

### 백엔드 런타임 흐름

- `main.py` 는 앱 조립과 라우터 등록 중심입니다.
- 인증, 마이페이지, 리뷰, 관리자 기능은 `router -> service -> repository` 흐름을 따릅니다.
- `repository_normalized` 는 호환 façade 성격을 유지하되, 실제 query와 write 책임은 세부 repository로 계속 이동하는 방향을 사용합니다.
- `storage` 는 adapter 중심으로, `config` 는 설정 파싱 중심으로 정리되어 있습니다.

## 프론트 구조

- 상위 App coordinator가 화면 상태를 조합합니다.
- `useApp*` 계열 hook이 데이터, 액션, 라우팅, 초기화 흐름을 분담합니다.
- 주요 화면 컴포넌트는 orchestration과 render responsibility를 분리합니다.

### 프론트 계층 다이어그램

```mermaid
flowchart TD
    A["App.tsx"] --> B["Coordinator hooks"]
    B --> C["State / loaders / actions / navigation"]
    C --> D["Stores and API client"]
    B --> E["Stage components"]
    E --> F["Leaf components"]
```

### 프론트 런타임 흐름

- `App.tsx` 는 coordinator 반환값을 받아 stage와 UI에 전달합니다.
- 상위 hook은 state, loaders, actions, navigation, bootstrap 책임을 나눠 가집니다.
- 최근 리팩토링 기준으로 `route actions`, `tab loaders`, `shell navigation`, `bootstrap`, `view models`는 보조 helper와 binding 계층을 통해 결합도를 낮췄습니다.

## 인증과 계정 구조

```mermaid
flowchart TD
    A["Provider login button"] --> B["Worker/FastAPI auth entry"]
    B --> C["Provider OAuth exchange"]
    C --> D["user_identity lookup or create"]
    D --> E["user session issue"]
    E --> F["Frontend auth query handling"]
```

- 계정과 provider identity를 분리합니다.
- `user` 는 서비스 계정입니다.
- `user_identity` 는 외부 provider 연결입니다.
- 같은 이메일이어도 자동 병합하지 않습니다.

## 실시간 알림 구조

```mermaid
flowchart LR
    A["Comment or reply"] --> B["Notification row create"]
    B --> C["Broker publish"]
    C --> D["SSE stream"]
    D --> E["notification-store"]
    E --> F["Badge / panel UI"]
```

- 알림 목록은 REST로 조회합니다.
- 실시간 반영은 SSE 스트림으로 수행합니다.
- `created`, `read`, `all-read`, `deleted`, `heartbeat` 이벤트를 구분합니다.

## 설계 원칙

- public behavior는 유지
- mixed responsibility는 줄이기
- helper/module 분리 시 불필요한 indirection은 피하기
- 과분할보다 명확한 책임 경계를 우선
- façade는 호환성 가치가 있을 때만 유지

## 관련 위키

- [PRD Compliance](PRD-Compliance)
- [Screen Spec](Screen-Spec)
- [Auth and Identity](Auth-and-Identity)
- [Notification SSE Architecture](Notification-SSE-Architecture)
- [Community Routes](Community-Routes)
- [Code Flow Diagrams](Code-Flow-Diagrams)
- [Refactor Roadmap](Refactor-Roadmap)
