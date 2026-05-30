# 인증과 계정

## 목적

JamIssue는 서비스 계정과 소셜 로그인 provider identity를 분리해서 관리합니다.

지원 provider:

- Naver
- Kakao

## Web Front 계정 연동 contract

Web Front는 provider URL을 로그인과 계정 연동으로 나눠 사용합니다.

- 비로그인 일반 로그인 버튼은 `/api/auth/providers`의 `loginUrl`을 사용합니다.
- 로그인 상태의 계정 연동 버튼은 `/api/auth/providers`의 `linkUrl`을 사용합니다.
- 연결 상태는 `auth.user.linkedProviders`를 기준으로 표시합니다.
- 이미 연결된 provider는 `연결됨` 상태로만 표시하고 연동 버튼으로 노출하지 않습니다.
- `linkUrl`이 없거나 provider가 disabled이면 연동 버튼을 노출하지 않습니다.

Backend Worker는 로그인된 사용자가 다른 provider의 `/api/auth/{provider}/login`을 호출하는 오사용을 link-mode OAuth state로 방어합니다. 이 guard는 방어막이며, Web Front의 정상 계정 연동 경로는 계속 `linkUrl`입니다.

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

## 상세 OAuth 흐름

### 시작

사용자가 Naver/Kakao 로그인 버튼을 누르면 Worker는 provider 인증 URL을 생성합니다.

필수 요소:

- provider client id
- redirect URI
- state
- scope
- frontend return URL

state는 callback에서 반드시 검증합니다.

### callback

callback에서 처리할 것:

1. `code` 존재 확인
2. `state` 일치 확인
3. provider token endpoint 호출
4. access token 확인
5. provider profile 조회
6. `user_identity` 조회
7. 없으면 service user와 identity 생성
8. session 발급
9. frontend로 redirect

### 실패 처리

| 실패 | 처리 |
| --- | --- |
| code 없음 | 로그인 실패로 redirect |
| state mismatch | 인증 실패 처리 |
| token exchange 실패 | provider 오류로 처리 |
| profile 조회 실패 | 인증 실패 처리 |
| session secret 없음 | 503으로 차단 |
| DB 저장 실패 | 계정 생성 실패 처리 |

## 계정과 identity 분리 이유

provider identity를 service user와 분리하는 이유:

- 같은 사용자가 여러 provider를 쓸 수 있습니다.
- provider id는 서비스 user id와 의미가 다릅니다.
- provider 장애가 service account를 직접 훼손하면 안 됩니다.
- 앱 전환 후에도 내부 user id를 안정적으로 유지해야 합니다.

## 세션 기준

session에는 최소한 아래 정보만 담습니다.

- service user id
- provider 또는 identity hint
- 만료 시각
- 서명 정보

담지 말아야 할 것:

- provider access token 원문
- service key
- 불필요한 개인정보

## 권한 기준

사용자 데이터 접근은 session user 기준입니다.

검증 대상:

- 내 마이페이지
- 내 알림
- 내 스탬프
- 내 리뷰 수정/삭제
- 내 댓글 수정/삭제
- 내 코스 수정/삭제

운영자 권한은 일반 사용자 UI에 노출하지 않는 방향이 우선입니다. 별도 관리자 도메인은 아직 미정입니다.

## 앱 전환 시 주의

별도 앱 레포가 생겨도 backend 인증 계약은 이 저장소가 소유합니다.

앱에서 필요한 것:

- OAuth 시작 URL
- callback 후 session 처리 방식
- `/api/auth/me` 또는 equivalent user 확인
- session 만료 handling
- 인증 실패 error shape

## 테스트 시나리오

- Kakao provider 설정 조회
- Naver provider 설정 조회
- OAuth state mismatch 실패
- session secret 누락 시 OAuth/session 발급 차단
- 로그인 후 `/api/auth/me` 성공
- 익명 사용자 protected endpoint 실패
- 다른 사용자 데이터 접근 실패
