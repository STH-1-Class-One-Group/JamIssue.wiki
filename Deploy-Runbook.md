# Deploy Runbook

## 운영 배포 구조
- Frontend: Cloudflare Pages
- API/Auth Edge: Cloudflare Worker
- Data/Auth persistence: Supabase

## main 배포 기준
- `main` 머지 후 GitHub Actions가 실행됩니다.
- 실제 운영 배포는 Cloudflare 경로만 사용합니다.
- GitHub Pages legacy 배포는 비활성화되어 있습니다.

## 배포 확인 항목
- `backend`
- `frontend`
- `deploy-pages`
- `deploy-worker`
- `smoke`
- `protected-smoke`
- `Analyze (python)`
- `Analyze (javascript-typescript)`

## 문서-only 변경
- `[skip ci]` 문서 커밋은 일반 배포를 유발하지 않도록 운용합니다.
