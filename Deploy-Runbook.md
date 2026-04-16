# Deploy Runbook

## 운영 배포 구조

- Frontend: Cloudflare Pages
- API/Auth Edge: Cloudflare Worker
- Data/Auth persistence: Supabase

```mermaid
flowchart LR
    A["GitHub main"] --> B["GitHub Actions"]
    B --> C["Cloudflare Pages<br/>daejeon-jamissue-pages"]
    B --> D["Cloudflare Worker<br/>daejeon-jamissue-api"]
    D --> E["Supabase"]
    C --> F["https://daejeon.jamissue.com"]
    D --> G["https://api.daejeon.jamissue.com"]
```

## main 배포 기준

- `main` 머지 후 GitHub Actions가 실행됩니다.
- 실제 운영 배포는 Cloudflare 경로만 사용합니다.
- GitHub Pages legacy 배포는 비활성화되어 있습니다.

## GitHub Actions 워크플로

### 배포 및 검증 흐름

```mermaid
flowchart TD
    A["Push or merge to main"] --> B["ci workflow"]
    B --> C["backend"]
    B --> D["frontend"]
    B --> E["deploy-pages"]
    B --> F["deploy-worker"]
    E --> G["Cloudflare Pages production"]
    F --> H["Cloudflare Worker production"]
    G --> I["smoke"]
    H --> I
    I --> J["protected-smoke"]
    A --> K["Analyze (python)"]
    A --> L["Analyze (javascript-typescript)"]
```

### `ci.yml`

- 프론트 `npm ci`, `npm run lint`, `npm run typecheck`, `npm run build`
- 백엔드 테스트와 정적 검증

### `cloudflare-pages.yml`

- PR에서는 preview 배포
- `main` push에서는 production 배포

### `cloudflare-worker.yml`

- PR에서는 validation 또는 dry-run 성격 검증
- `main` push에서는 production 배포

### `public-event-sync.yml`

- 정기 실행으로 공개 행사 데이터를 수집하고 반영

## 배포 확인 항목

- `backend`
- `frontend`
- `deploy-pages`
- `deploy-worker`
- `smoke`
- `protected-smoke`
- `Analyze (python)`
- `Analyze (javascript-typescript)`

## 설정값 위치

### GitHub Repository Secrets

위치:
`GitHub > Repository > Settings > Secrets and variables > Actions > Repository secrets`

- `CLOUDFLARE_API_TOKEN`
- `CLOUDFLARE_ACCOUNT_ID`
- `EVENT_IMPORT_TOKEN`

### GitHub Repository Variables

위치:
`GitHub > Repository > Settings > Secrets and variables > Actions > Repository variables`

- `PUBLIC_APP_BASE_URL`
- `PUBLIC_NAVER_MAP_CLIENT_ID`

### Cloudflare Worker Variables

위치:
`Cloudflare Dashboard > Workers & Pages > daejeon-jamissue-api > Settings > Variables and Secrets > Variables`

- `APP_ENV`
- `APP_SESSION_HTTPS`
- `APP_FRONTEND_URL`
- `APP_CORS_ORIGINS`
- `APP_NAVER_LOGIN_CLIENT_ID`
- `APP_NAVER_LOGIN_CALLBACK_URL`
- `APP_KAKAO_LOGIN_CLIENT_ID`
- `APP_KAKAO_LOGIN_CALLBACK_URL`
- `APP_STORAGE_BACKEND`
- `APP_SUPABASE_URL`
- `APP_SUPABASE_STORAGE_BUCKET`

### Cloudflare Worker Secrets

위치:
`Cloudflare Dashboard > Workers & Pages > daejeon-jamissue-api > Settings > Variables and Secrets > Secrets`

- `APP_SESSION_SECRET`
- `APP_JWT_SECRET`
- `APP_DATABASE_URL`
- `APP_SUPABASE_SERVICE_ROLE_KEY`
- `APP_NAVER_LOGIN_CLIENT_SECRET`
- `APP_KAKAO_LOGIN_CLIENT_SECRET`
- `APP_EVENT_IMPORT_TOKEN`

### Cloudflare Pages Custom Domain

위치:
`Cloudflare Dashboard > Workers & Pages > daejeon-jamissue-pages > Custom domains`

확인값:
- production domain: `daejeon.jamissue.com`
- preview domain: `*.pages.dev`

### 네이버 개발자센터

입력값:

- 서비스 URL: `https://daejeon.jamissue.com`
- Callback URL: `https://api.daejeon.jamissue.com/api/auth/naver/callback`

### 카카오 개발자센터

입력값:

- Redirect URI: `https://api.daejeon.jamissue.com/api/auth/kakao/callback`
- Worker 변수와 secret 값이 동일한 운영 기준을 사용해야 합니다.

## 문서-only 변경

- `[skip ci]` 문서 커밋은 일반 배포를 유발하지 않도록 운용합니다.
- GitHub Pages legacy 배포는 제거되어, 문서-only 커밋이 Cloudflare 배포를 다시 일으키지 않습니다.

## 장애 확인 포인트

### 행사 API가 비어 있을 때

확인 순서:
1. `public-event-sync` 마지막 실행 성공 여부
2. `EVENT_IMPORT_TOKEN` / `APP_EVENT_IMPORT_TOKEN` 값 일치 여부
3. `public_data_source.last_imported_at` 갱신 여부

### 로그인 제공자가 비활성화될 때

확인 순서:
1. Worker 변수와 secret 등록 여부
2. provider callback URL 일치 여부
3. 네이버 또는 카카오 개발자센터 설정 일치 여부

### Pages 반영이 안 보일 때

확인 순서:
1. `deploy-pages` 잡 성공 여부
2. Cloudflare Pages production 배포 시각 확인
3. `smoke` / `protected-smoke` 결과 확인

### Worker 반영이 안 보일 때

확인 순서:
1. `deploy-worker` 잡 성공 여부
2. Cloudflare Worker production 배포 시각 확인
3. 인증 callback, 행사 import, SSE 엔드포인트 실제 응답 확인
