# 배포 런북

## 운영 배포 구조

JamIssue 운영 경로는 Cloudflare Pages와 Cloudflare Worker를 기준으로 합니다.

```mermaid
flowchart LR
    A["GitHub main"] --> B["GitHub Actions"]
    B --> C["Cloudflare Pages"]
    B --> D["Cloudflare Worker"]
    C --> E["daejeon.jamissue.com"]
    D --> F["api.daejeon.jamissue.com"]
    D --> G["Supabase"]
```

## 운영 도메인

- 프론트: [https://daejeon.jamissue.com](https://daejeon.jamissue.com)
- API: [https://api.daejeon.jamissue.com](https://api.daejeon.jamissue.com)
- Pages 프로젝트: `daejeon-jamissue-pages`
- Worker 프로젝트: `daejeon-jamissue-api`

## 배포 기준

- 코드 변경 PR은 `main` 머지 후 CI와 Cloudflare 배포를 확인합니다.
- 문서-only 변경은 `[skip ci]`를 사용할 수 있습니다.
- 문서-only 변경에서 Pages/Worker 배포가 돌면 워크플로우 조건을 점검합니다.
- Cloudflare 대시보드의 최근 배포 시간과 GitHub Actions 표시가 항상 같은 의미는 아닙니다.

## Worker 환경 변수

Worker 변수는 Cloudflare Dashboard의 Workers & Pages 설정에서 관리합니다.

필수 변수:

- `APP_FRONTEND_URL`
- `APP_CORS_ORIGINS`
- `APP_NAVER_LOGIN_CALLBACK_URL`
- `APP_KAKAO_LOGIN_CALLBACK_URL`
- `PUBLIC_APP_BASE_URL`

필수 secret:

- Naver OAuth client id/secret
- Kakao REST API key/client secret
- Supabase URL/key
- Session signing secret

## OAuth Redirect URI

Naver/Kakao 개발자 콘솔에는 운영 API callback 주소를 등록합니다.

- `https://api.daejeon.jamissue.com/api/auth/naver/callback`
- `https://api.daejeon.jamissue.com/api/auth/kakao/callback`

## 배포 후 확인

필수 확인:

- [https://daejeon.jamissue.com](https://daejeon.jamissue.com) 접속
- `GET /api/health`
- `GET /api/auth/providers`
- `GET /api/bootstrap`
- 로그인 진입과 callback 실패/성공 경로
- protected smoke 또는 수동 인증 smoke

## 관련 문서

- [트러블슈팅](Troubleshooting)
- [API 호환성 정책](API-Compatibility-Policy)
- [인증과 계정](Auth-and-Identity)
