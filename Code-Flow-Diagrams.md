# 코드 흐름 다이어그램

JamIssue의 주요 실행 흐름을 Mermaid로 정리합니다.

## 배포 흐름

```mermaid
flowchart LR
    A["main merge"] --> B["GitHub Actions"]
    B --> C["Pages build"]
    B --> D["Worker deploy"]
    C --> E["daejeon.jamissue.com"]
    D --> F["api.daejeon.jamissue.com"]
```

## 로그인 흐름

```mermaid
flowchart TD
    A["login click"] --> B["OAuth start"]
    B --> C["provider auth"]
    C --> D["callback code"]
    D --> E["token exchange"]
    E --> F["profile lookup"]
    F --> G["identity mapping"]
    G --> H["session issue"]
```

## 지도 bootstrap 흐름

```mermaid
flowchart TD
    A["client request"] --> B["Worker route"]
    B --> C["base data service"]
    C --> D["Supabase adapter"]
    D --> E["row data"]
    E --> F["DTO mapper"]
    F --> G["client response"]
```

## 알림 흐름

```mermaid
flowchart TD
    A["comment event"] --> B["notification write"]
    B --> C["SSE event"]
    C --> D["client store"]
    D --> E["notification panel"]
```

## 리팩터 목표 흐름

```mermaid
flowchart LR
    A["routing"] --> B["use case"]
    B --> C["repository / adapter"]
    C --> D["mapper"]
    D --> E["response"]
```

## 관련 문서

- [아키텍처 개요](Architecture-Overview)
- [리팩터 로드맵](Refactor-Roadmap)
- [Refactor Agent Handoff](Refactor-Agent-Handoff)
