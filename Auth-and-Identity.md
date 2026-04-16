# Auth and Identity

## 지원 로그인
- 네이버 로그인
- 카카오 로그인

## 계정 구조
- 사용자 기본 엔티티와 provider identity를 분리합니다.
- 하나의 사용자에 여러 provider identity가 연결될 수 있습니다.

### `user`
- 서비스 내부 기준 계정입니다.
- 후기, 댓글, 스탬프, 코스는 `user.user_id`를 기준으로 연결됩니다.

### `user_identity`
- 외부 로그인 연결 정보입니다.
- `provider`
- `provider_user_id`
- `user_id`

## 이메일 기준 자동 병합 금지
- 같은 이메일이라고 해서 네이버/카카오 계정을 자동 병합하지 않습니다.
- 계정 병합은 명시적 연결일 때만 수행하는 방향을 유지합니다.

## 운영 시 주의점
- Redirect URI는 운영 주소와 정확히 일치해야 합니다.
- Worker 환경 변수와 provider 설정이 함께 맞아야 합니다.

## 회원 탈퇴 규칙
- 탈퇴는 `user_id` 기준으로 정리합니다.
- 정리 대상:
  - `user_identity`
  - `feed`
  - `feed_like`
  - `user_comment`
  - `user_stamp`
  - `travel_session`
  - `user_route`
  - `user_route_like`

## 댓글 삭제 규칙
- 댓글은 기본적으로 hard delete가 아니라 `is_deleted = true` 방식입니다.
- 부모 댓글이 사라져도 자식 문맥은 유지될 수 있습니다.
- `user_comment.parent_id` 는 self FK이며 `ON DELETE SET NULL` 규칙을 가집니다.

## 관련 개념
- `user`
- `user_identity`
- provider (`naver`, `kakao`)

## 참고 문서
- `account-identity-schema.md`
