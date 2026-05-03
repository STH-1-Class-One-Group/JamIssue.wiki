# 커뮤니티 경로

## 목적

커뮤니티 경로는 사용자가 실제 방문한 스탬프 기반 동선을 공개 경로로 발행하고, 다른 사용자가 이를 탐색할 수 있게 하는 기능입니다.

## 핵심 규칙

- 경로 발행은 로그인 사용자만 가능합니다.
- 발행 기준은 임의 장소 선택이 아니라 `travel_session`과 실제 스탬프 기록입니다.
- 공개 경로는 좋아요순, 최신순 등 탐색 기준을 가질 수 있습니다.
- 사용자 소유 데이터는 session user 기준으로 검증합니다.

## 데이터 흐름

```mermaid
flowchart TD
    A["travel_session"] --> B["stamped places"]
    B --> C["route draft"]
    C --> D["published community route"]
    D --> E["community route feed"]
    E --> F["route detail"]
```

## API 호환성 주의

앱 전환을 고려하면 community route 응답 shape는 안정적으로 유지해야 합니다.

주의할 변경:

- route id 형식 변경
- place list field 변경
- like count field 변경
- owner 표시 방식 변경
- pagination 방식 변경

## 관련 문서

- [API 호환성 정책](API-Compatibility-Policy)
- [아키텍처 개요](Architecture-Overview)
- [PRD 구현 현황](PRD-Compliance)
