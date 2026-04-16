# Auth and Identity

## 지원 로그인

- 네이버 로그인
- 카카오 로그인

## 계정 구조 개요

JamIssue는 내부 서비스 계정과 소셜 로그인 식별자를 분리합니다.

```mermaid
flowchart TD
    A["Provider login"] --> B["OAuth callback"]
    B --> C["user_identity lookup"]
    C --> D{"identity exists?"}
    D -->|yes| E["existing user session issue"]
    D -->|no| F["create identity or explicit link"]
    F --> G["user_id binding"]
    G --> H["session issue"]
```

## 데이터 모델 관계

```mermaid
erDiagram
    USER ||--o{ USER_IDENTITY : has
    USER ||--o{ FEED : writes
    USER ||--o{ USER_COMMENT : writes
    USER ||--o{ USER_STAMP : earns
    USER ||--o{ TRAVEL_SESSION : owns
    USER ||--o{ USER_ROUTE : publishes

    USER {
      string user_id
    }

    USER_IDENTITY {
      string provider
      string provider_user_id
      string user_id
    }
```

## `user`

- 서비스 내부 고유 계정
- 모든 피드, 댓글, 스탬프, 경로는 `user.user_id` 를 참조

## `user_identity`

- 외부 로그인 연결 정보
- `provider`
- `provider_user_id`
- `user_id`

즉, 네이버와 카카오는 하나의 `user_id` 아래에 여러 identity로 연결될 수 있습니다.

## 로그인과 연결 흐름

### 기본 로그인

```mermaid
sequenceDiagram
    participant U as User
    participant P as Provider
    participant A as Auth service
    participant I as user_identity
    participant S as Session

    U->>P: provider login
    P->>A: callback
    A->>I: provider_user_id lookup
    I-->>A: linked user or none
    A->>S: session issue
    S-->>U: signed in
```

### 계정 연결

```mermaid
flowchart TD
    A["Signed-in user"] --> B["Start provider link flow"]
    B --> C["Provider callback"]
    C --> D{"same provider already linked?"}
    D -->|yes| E["reuse existing identity"]
    D -->|no| F["bind provider identity to current user_id"]
    F --> G["linked session state"]
```

## 같은 이메일 자동 병합 금지

같은 이메일이라고 해서 네이버, 카카오 계정을 자동으로 합치지 않습니다.

이유:
- 제공자마다 이메일 정책이 다를 수 있음
- 공유 메일, 임시 메일, 이메일 누락 가능성 존재
- 잘못된 자동 병합은 계정 탈취와 유사한 사고로 이어질 수 있음

따라서:
- 기본 로그인은 제공자별 별도 identity 기준
- 계정 통합은 명시적 연결일 때만 수행

## 운영 시 주의사항

- Redirect URI는 운영 주소와 정확히 일치해야 합니다.
- Worker 환경 변수와 provider 설정이 함께 맞아야 합니다.
- provider 추가 시에도 `user` 와 `user_identity` 분리 원칙은 유지합니다.

## 회원 탈퇴 규칙

회원 탈퇴는 `user_id` 기준으로 정리합니다.

정리 대상:
- `user_identity`
- `feed`
- `feed_like`
- `user_comment`
- `user_stamp`
- `travel_session`
- `user_route`
- `user_route_like`

효과:
- 내부 계정 기준으로 기록이 정리됨
- 외부 로그인 수단이 바뀌어도 삭제 기준은 흔들리지 않음

## 댓글 삭제 규칙

### 댓글 직접 삭제

- hard delete가 아니라 `is_deleted = true`
- 본문은 비우고, 대댓글 문맥은 유지
- 화면에는 `삭제된 댓글입니다.` 로 표시

### 피드 삭제

- 피드가 삭제되면 해당 피드 아래 댓글, 좋아요는 함께 정리

### `parent_id` 규칙

- `user_comment.parent_id` 는 self FK
- `ON DELETE SET NULL`
- 부모 댓글이 사라져도 자식 댓글은 유지 가능

## 관련 개념

- `user`
- `user_identity`
- provider (`naver`, `kakao`)

## 참고 문서

- `account-identity-schema.md`
