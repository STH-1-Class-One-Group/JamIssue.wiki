# Auth and Identity

## 지원 로그인
- 네이버 로그인
- 카카오 로그인

## 계정 구조
- 사용자 기본 엔티티와 provider identity를 분리합니다.
- 하나의 사용자에 여러 provider identity가 연결될 수 있습니다.

## 운영 시 주의점
- Redirect URI는 운영 주소와 정확히 일치해야 합니다.
- Worker 환경 변수와 provider 설정이 함께 맞아야 합니다.

## 관련 개념
- `user`
- `user_identity`
- provider (`naver`, `kakao`)

## 참고 문서
- `account-identity-schema.md`
