# 알림 SSE 구조

## 목적

JamIssue 알림은 댓글, 답글, 시스템 알림 등을 사용자가 즉시 확인할 수 있도록 설계합니다.

기존 REST 목록 조회는 유지하되, 실시간 반영은 SSE로 보강합니다.

## 목표

- 알림 목록이 새로고침 없이 갱신됩니다.
- 읽음, 전체 읽음, 삭제 상태가 client/server에서 일관되게 유지됩니다.
- SSE가 실패해도 REST 조회로 fallback할 수 있습니다.
- 알림 payload shape는 web/app 호환성을 위해 안정적으로 유지합니다.

## 흐름

```mermaid
flowchart TD
    A["댓글/답글/이벤트 발생"] --> B["notification 저장"]
    B --> C["SSE event 발행"]
    C --> D["client notification store"]
    D --> E["알림 UI 갱신"]
    E --> F["읽음/삭제 action"]
    F --> G["Worker API"]
    G --> B
```

## API 기준

주요 동작:

- 알림 목록 조회
- 단일 알림 읽음
- 전체 읽음
- 알림 삭제
- SSE 연결

주의할 점:

- event name 변경 금지
- payload field 삭제 금지
- 인증 없는 SSE 접근 차단
- owner 검증 유지

## 관련 문서

- [API 호환성 정책](API-Compatibility-Policy)
- [인증과 계정](Auth-and-Identity)
- [아키텍처 개요](Architecture-Overview)
