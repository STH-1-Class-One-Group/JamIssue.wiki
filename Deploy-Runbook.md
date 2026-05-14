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
- 운영 백엔드는 Worker-first입니다. FastAPI는 로컬 검증과 레거시 origin fallback 성격으로 유지합니다.

## Worker 책임 경계

| 계층 | 책임 |
| --- | --- |
| `index.ts` | composition root, fetch error boundary |
| `runtime/routing.ts` | preflight, exact/pattern dispatch, fallback handoff |
| `runtime/route-registry.ts` | route 목록과 handler 연결 |
| `runtime/proxy.ts` | FastAPI legacy origin fallback proxy |
| `runtime/base-data-*` | bootstrap/map-bootstrap read-model 조회, mapping, assembling |
| `services/*-domain/repository.ts` | Supabase REST persistence boundary |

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
- UI/UX 변경이 있으면 [UI/UX QA 매트릭스](UI-UX-QA-Matrix)의 관련 `UIUX-###` ID 확인

Worker 구조 변경 PR에서 추가 확인:

- route registry 테스트
- response shape 회귀 테스트
- OAuth state mismatch 테스트
- missing session secret 테스트
- public import token 테스트
- numeric literal quality gate
- UTF-8 integrity check
- tracked Worker `.ts` one-line blob 방지 검사

## 관련 문서

- [트러블슈팅](Troubleshooting)
- [API 호환성 정책](API-Compatibility-Policy)
- [인증과 계정](Auth-and-Identity)

## Config hardening 운영 기준

운영 값, 좌표, 시간, 용량, 레이아웃 수치는 기능 코드에 직접 흩어두지 않고 소유권 있는 config 또는 token에 둡니다.

| 영역 | 기준 위치 |
| --- | --- |
| 지도/좌표/마커 | `src/config/mapConfig.ts` |
| UI token과 visual config | `src/config/uiTokenConfig.ts`, `src/styles/tokens.css` |
| 프론트 런타임 limit | `src/config/runtimeLimitConfig.ts` |
| Worker runtime | `deploy/api-worker-shell/config/runtime.ts` |
| FastAPI local/fallback runtime | `backend/app/runtime_config.py` |
| 허용 예외 | `config/numeric-literal-allowlist.json` |

관련 검증:

```bash
npm run check:numeric-literals
```

## 상세 배포 절차

### 코드 변경 PR

1. PR이 `main`을 대상으로 하는지 확인합니다.
2. CI가 `lint`, `typecheck`, `test`, `build`를 통과하는지 확인합니다.
3. Worker 관련 변경이면 Worker 배포 workflow가 실행되는지 확인합니다.
4. Frontend 관련 변경이면 Pages 배포 workflow가 실행되는지 확인합니다.
5. 배포 완료 후 smoke와 protected smoke를 확인합니다.
6. 운영 도메인에서 수동 확인이 필요한 경우 직접 접속합니다.

### 문서-only 변경

문서-only 변경은 운영 배포가 필요하지 않습니다.

권장:

- 커밋 메시지에 `[skip ci]` 사용
- Wiki-only 변경은 Wiki repository에만 push
- repo docs 변경은 PR 본문에 배포 영향 없음 명시

확인:

- 코드 파일이 섞이지 않았는지
- `package.json`, workflow, Worker 파일이 변경되지 않았는지
- GitHub Actions가 불필요하게 실행되지 않았는지

## GitHub Actions 기준

| Workflow | 목적 | 실행 기준 |
| --- | --- | --- |
| CI | lint/typecheck/test/build | 코드 PR 또는 main 변경 |
| Cloudflare Pages | 프론트 배포 | 프론트 관련 main 변경 |
| Cloudflare Worker | API 배포 | Worker 관련 main 변경 |
| production smoke | 운영 확인 | 배포 후 확인 |
| protected smoke | 인증 필요 경로 확인 | 보호 경로 변경 또는 운영 smoke |
| node cache image | node 의존성 캐시 | 캐시 이미지 갱신 |

## 환경 변수 상세

### Pages 변수

| 변수 | 용도 |
| --- | --- |
| `PUBLIC_APP_BASE_URL` | 프론트가 호출할 API base URL |

### Worker variables

| 변수 | 용도 |
| --- | --- |
| `APP_FRONTEND_URL` | OAuth 완료 후 돌아갈 프론트 URL |
| `APP_CORS_ORIGINS` | 허용할 CORS origin |
| `APP_NAVER_LOGIN_CALLBACK_URL` | Naver OAuth callback |
| `APP_KAKAO_LOGIN_CALLBACK_URL` | Kakao OAuth callback |
| `PUBLIC_APP_BASE_URL` | 외부에 노출되는 API base URL |

### Worker secrets

| Secret | 용도 |
| --- | --- |
| Naver client id | Naver OAuth |
| Naver client secret | Naver OAuth token exchange |
| Kakao REST API key | Kakao OAuth |
| Kakao client secret | Kakao OAuth token exchange |
| Supabase URL | Supabase REST endpoint |
| Supabase service key | 서버 측 데이터 접근 |
| Session secret | session 서명 |
| Public import token | 내부 import 보호 |

## 배포 실패 대응

| 증상 | 확인 |
| --- | --- |
| GitHub Actions에는 배포가 안 보임 | Cloudflare 자동 배포인지, skip ci인지 확인 |
| Cloudflare에는 최신 배포가 있음 | Pages/Worker 자체 배포 로그 확인 |
| smoke 실패 | API base URL, Worker env, session secret 확인 |
| OAuth callback 실패 | provider console redirect URI와 Worker env 비교 |
| CORS 실패 | `APP_CORS_ORIGINS` 확인 |
| protected smoke 실패 | session 발급, cookie domain, secret 확인 |

## 롤백 기준

롤백이 필요한 경우:

- 운영 접속 불가
- 로그인 전체 실패
- API bootstrap 실패
- data shape 변경으로 프론트 렌더 실패
- 보안 secret 누락으로 session 발급 실패

우선순위:

1. Cloudflare 이전 배포 rollback 가능 여부 확인
2. main revert PR 생성
3. Worker env/secret 누락이면 코드 rollback보다 설정 복구 우선
4. 데이터 문제면 [데이터 운영](Data-Operations) 기준으로 복구

## 배포 완료 체크리스트

- [ ] GitHub Actions 필수 check 통과
- [ ] Cloudflare Pages 최신 배포 확인
- [ ] Cloudflare Worker 최신 배포 확인
- [ ] `GET /api/health` 확인
- [ ] `GET /api/auth/providers` 확인
- [ ] `GET /api/bootstrap` 확인
- [ ] 운영 웹 접속 확인
- [ ] OAuth provider 진입 확인
- [ ] protected smoke 확인
- [ ] UI/UX 변경 시 관련 `UIUX-###` 자동 테스트 또는 수동 QA 근거 확인
- [ ] 관련 issue/PR에 배포 근거 기록
