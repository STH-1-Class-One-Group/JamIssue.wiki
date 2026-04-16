# Notification SSE Architecture

JamIssue 알림은 마이페이지 전체 재조회에만 의존하지 않고, 알림 도메인을 분리한 뒤 SSE로 즉시 반영하는 구조를 사용합니다.

## 목표

- 댓글 또는 대댓글 생성 시 상대방 화면의 알림 배지가 새로고침 없이 갱신
- 알림 목록도 같은 이벤트로 즉시 갱신
- 읽음, 전체 읽음, 삭제는 서버 상태와 클라이언트 상태를 함께 동기화
- 기존 REST 목록 조회를 유지하면서 실시간 반영만 SSE로 보강

## 전체 구조

```mermaid
flowchart LR
    A["Comment or reply action"] --> B["FastAPI service"]
    B --> C["Repository writes user_notification"]
    C --> D["Notification broker publish"]
    D --> E["SSE stream (/api/my/notifications/stream)"]
    E --> F["notification-store"]
    F --> G["Bell badge"]
    F --> H["My page notification panel"]
    I["REST /api/my/notifications"] --> F
```

## 서버 측 구성

- `user_notification` 테이블에 알림 row 저장
- 댓글 생성 성공 후 알림 row를 만든 다음 broker에 publish
- `GET /api/my/notifications/stream` 가 SSE 스트림 제공
- 읽음, 전체 읽음, 삭제도 broker를 통해 후속 이벤트 전달

## 클라이언트 측 구성

- `src/store/notification-store.ts` 가 알림 상태의 source of truth 역할 수행
- 로그인 상태에서 앱 전역이 SSE 연결 유지
- 종 아이콘과 마이페이지 알림 패널은 store 값을 직접 사용
- `myPage` 응답은 유지하되 렌더 시점에 알림 상태는 store 값과 합성

## 댓글 생성부터 알림 반영까지

```mermaid
sequenceDiagram
    participant U as User
    participant F as Frontend
    participant S as Review Service
    participant R as Repository
    participant B as Notification Broker
    participant C as Client SSE Store

    U->>F: 댓글 또는 대댓글 작성
    F->>S: create_comment request
    S->>R: comment 저장
    S->>R: notification row 저장
    R-->>S: 저장 결과
    S->>B: notification.created publish
    B-->>C: SSE event 전달
    C->>C: unreadCount / 목록 갱신
    C-->>F: 배지와 목록 UI 즉시 반영
```

## 읽음 처리 흐름

```mermaid
sequenceDiagram
    participant U as User
    participant F as Frontend
    participant API as Notification API
    participant DB as user_notification
    participant B as Notification Broker
    participant S as notification-store

    U->>F: 알림 읽음 처리
    F->>API: PATCH /api/notifications/{notificationId}/read
    API->>DB: is_read 갱신
    API->>B: notification.read publish
    B-->>S: notification.read event
    S->>S: unreadCount 감소
    S-->>F: UI 즉시 갱신
```

## 알림 생성 규칙

- 일반 댓글: 리뷰 작성자에게 `review-comment`
- 대댓글: 부모 댓글 작성자에게 `comment-reply`
- 자기 자신에게는 알림 생성 안 함
- 리뷰 작성자와 부모 댓글 작성자가 같으면 중복 알림 생성 안 함

## API

### `GET /api/my/notifications`

- 현재 사용자 알림 목록 조회
- 최근 알림을 최신순으로 반환

### `GET /api/my/notifications/stream`

- SSE 스트림
- 인증 쿠키 필요
- 최초 연결 시 `connected` 이벤트 전달
- 유휴 상태에서는 `heartbeat` 전달

### `PATCH /api/notifications/{notificationId}/read`

- 단건 읽음 처리

### `PATCH /api/notifications/read-all`

- 전체 읽음 처리

### `DELETE /api/notifications/{notificationId}`

- 단건 삭제

## SSE 이벤트 규격

### `connected`

```json
{ "connected": true }
```

### `notification.created`

```json
{
  "notification": {
    "id": "2",
    "type": "review-comment",
    "title": "commenter님이 내 피드에 댓글을 남겼어요.",
    "body": "SSE live comment",
    "createdAt": "03. 26. 13:04",
    "isRead": false,
    "reviewId": "1",
    "commentId": "2",
    "routeId": null,
    "actorName": "commenter"
  },
  "unreadCount": 2
}
```

### `notification.read`

```json
{
  "notificationId": "2",
  "unreadCount": 1
}
```

### `notification.all-read`

```json
{
  "updated": 3,
  "unreadCount": 0
}
```

### `notification.deleted`

```json
{
  "notificationId": "2",
  "unreadCount": 0
}
```

### `heartbeat`

```json
{ "ok": true }
```

## 구현 파일

### 백엔드

- `backend/app/main.py`
- `backend/app/db_models.py`
- `backend/app/models.py`
- `backend/app/repository_normalized.py`
- `backend/app/notification_broker.py`
- `backend/app/services/review_service.py`
- `backend/app/services/notification_service.py`

### 프론트엔드

- `src/store/notification-store.ts`
- `src/components/GlobalNotificationCenter.tsx`
- `src/components/notifications/NotificationPanel.tsx`
- `src/components/notifications/useNotificationPanelActions.ts`

## 운영 주의사항

- 현재 broker는 in-memory 구현입니다.
- 단일 프로세스, 단일 인스턴스 기준에서는 정상 동작합니다.
- 멀티 인스턴스 또는 수평 확장 시 Redis pub/sub 같은 외부 브로커로 교체가 필요합니다.
- SSE 인터페이스는 유지하고 broker 구현만 교체하는 방향을 권장합니다.
- SSE 연결이 실패해도 REST 목록 조회는 동작해야 하므로, 클라이언트는 REST 기반 기본 흐름을 계속 유지합니다.

## 검증 포인트

- 댓글 생성 후 상대방 unread badge가 즉시 증가하는지 확인
- 알림 패널이 새로고침 없이 갱신되는지 확인
- 단건 읽음, 전체 읽음, 삭제 후 unread count가 즉시 맞는지 확인
- SSE 연결 실패 시에도 REST 목록 조회만으로 기본 알림 기능이 유지되는지 확인
