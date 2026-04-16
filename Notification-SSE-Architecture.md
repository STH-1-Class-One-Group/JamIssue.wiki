# Notification SSE Architecture

## 목표
- 알림 목록은 REST로 제공하면서도, 읽음/삭제/신규 알림을 실시간 반영합니다.

## 현재 구조
### 백엔드
- 알림 목록 조회 API
- 읽음 처리 API
- 전체 읽음 처리 API
- 삭제 API
- SSE 스트림 제공

### 프론트엔드
- 알림 store가 REST 목록과 SSE 이벤트를 함께 반영합니다.
- 실시간 이벤트가 도착하면 목록과 unread 상태를 갱신합니다.

## API
- `GET /api/my/notifications`
- `GET /api/my/notifications/stream`
- `PATCH /api/notifications/{notificationId}/read`
- `PATCH /api/notifications/read-all`
- `DELETE /api/notifications/{notificationId}`

## SSE 이벤트
- `connected`
- `notification.created`
- `notification.read`
- `notification.all-read`
- `notification.deleted`
- `heartbeat`

## 운영 주의사항
- SSE 연결은 인증/세션 상태와 함께 동작합니다.
- 프론트는 연결 실패 시 목록 자체는 REST 기준으로 계속 볼 수 있어야 합니다.
- 실시간 이벤트는 최종 정합성을 REST 목록과 함께 맞춰야 합니다.
