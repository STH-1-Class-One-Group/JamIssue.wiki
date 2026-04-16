# Deploy Runbook

## 운영 배포 구조
- Frontend: Cloudflare Pages
- API/Auth Edge: Cloudflare Worker
- Data/Auth persistence: Supabase

## main 배포 기준
- `main` 머지 후 GitHub Actions가 실행됩니다.
- 실제 운영 배포는 Cloudflare 경로만 사용합니다.
- GitHub Pages legacy 배포는 비활성화되어 있습니다.

## GitHub Actions 워크플로
### `ci.yml`
- 프론트 `npm ci`, `npm run lint`, `npm run typecheck`, `npm run build`
- 백엔드 테스트

### `cloudflare-pages.yml`
- PR에서는 preview 배포
- `main` push에서는 production 배포

### `cloudflare-worker.yml`
- PR에서는 validation/dry-run 성격의 검증
- `main` push에서는 production 배포

### `public-event-sync.yml`
- 정기 실행으로 공개 행사 데이터를 수집/반영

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
- `CLOUDFLARE_API_TOKEN`
- `CLOUDFLARE_ACCOUNT_ID`
- `EVENT_IMPORT_TOKEN`

### GitHub Repository Variables
- `PUBLIC_APP_BASE_URL`
- `PUBLIC_NAVER_MAP_CLIENT_ID`

### Cloudflare Worker Variables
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
- `APP_SESSION_SECRET`
- `APP_JWT_SECRET`
- `APP_DATABASE_URL`
- `APP_SUPABASE_SERVICE_ROLE_KEY`
- `APP_NAVER_LOGIN_CLIENT_SECRET`
- `APP_KAKAO_LOGIN_CLIENT_SECRET`
- `APP_EVENT_IMPORT_TOKEN`

## 문서-only 변경
- `[skip ci]` 문서 커밋은 일반 배포를 유발하지 않도록 운용합니다.

## 장애 점검 포인트
### 행사 API가 비어 있을 때
- `public-event-sync` 실행 여부
- `EVENT_IMPORT_TOKEN` / `APP_EVENT_IMPORT_TOKEN` 일치 여부
- `public_data_source.last_imported_at` 갱신 여부

### 로그인 제공자가 비활성화될 때
- Worker 변수/시크릿 누락 여부
- provider callback URL 일치 여부
