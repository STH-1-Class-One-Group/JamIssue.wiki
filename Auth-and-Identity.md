# 인증과 계정

## 목적

JamIssue는 서비스 계정과 소셜 로그인 provider identity를 분리해서 관리합니다.

지원 provider:

- Naver
- Kakao

## 인증 흐름

```mermaid
flowchart TD
    A["로그인 버튼"] --> B["Worker OAuth 시작"]
    B --> C["Provider 인증"]
    C --> D["OAuth callback"]
    D --> E["token 교환"]
    E --> F["provider profile 조회"]
    F --> G["user_identity 조회 또는 생성"]
    G --> H["service user 연결"]
    H --> I["session cookie 발급"]
```

## 계정 모델

| 개념 | 설명 |
| --- | --- |
| `user` | JamIssue 서비스 사용자 |
| `user_identity` | provider별 외부 계정 연결 |
| provider | `naver`, `kakao` |

같은 이메일이라도 자동 병합하지 않습니다. provider의 고유 id와 내부 사용자 연결을 기준으로 판단합니다.

## 보안 원칙

- 비밀번호를 직접 저장하지 않습니다.
- OAuth provider에 인증을 위임합니다.
- session secret이 없으면 session/OAuth 발급을 막아야 합니다.
- state mismatch는 실패해야 합니다.
- 사용자 데이터는 session user 기준으로 접근 제어합니다.

## Kakao 로그인 기준

Kakao 로그인은 REST API key와 client secret을 Worker 환경 변수에 등록해서 사용합니다.

Callback URI:

- `https://api.daejeon.jamissue.com/api/auth/kakao/callback`

성공한 REST OAuth 흐름은 리팩터링 중 변경하지 않습니다.

## Naver 로그인 기준

Callback URI:

- `https://api.daejeon.jamissue.com/api/auth/naver/callback`

## 삭제/탈퇴 기준

계정 삭제는 단순 row 삭제가 아니라 사용자 데이터, identity, session, notification, review/comment 영향까지 확인해야 합니다.

권장 원칙:

- 사용자-facing copy 변경 금지
- 소유자 검증 유지
- provider 연결 해제와 서비스 계정 삭제 범위 구분

## 관련 문서

- [API 호환성 정책](API-Compatibility-Policy)
- [배포 런북](Deploy-Runbook)
- [알림 SSE 구조](Notification-SSE-Architecture)
