# Deploy Runbook

## 목적

이 문서는 `STH-1-Class-One-Group/JamIssue` 공개 저장소의 preview 배포와 검증 경계를 설명합니다.

Production deploy, production smoke, 운영 배포 승인, production incident 대응은 이 공개 저장소의 책임이 아닙니다. 해당 작업은 private repo/CI에서 처리합니다. 이 Wiki에는 private repo 이름, URL, secret을 기록하지 않습니다.

## 배포 대상

| 대상 | 공개 저장소 책임 |
| --- | --- |
| Cloudflare Pages preview | 소유 |
| frontend build validation | 소유 |
| production deploy | 소유하지 않음 |
| production smoke | 소유하지 않음 |
| Backend API deploy | 소유하지 않음 |
| DB migration | 소유하지 않음 |

## GitHub Actions

| Workflow | 목적 | 책임 |
| --- | --- | --- |
| `ci` | lint, typecheck, build, unit/integration/regression 검증 | Web Front |
| `cloudflare-pages` | PR/manual preview deploy 또는 build-only validation | Web Front |
| `CodeQL` | 정적 보안 분석 | Web Front |

이 공개 저장소에는 production deploy workflow와 production smoke workflow를 두지 않습니다.

## Cloudflare Pages 정책

- preview branch pattern: `preview-*`
- public repo workflow는 Cloudflare Pages `production_branch`를 생성하거나 수정하지 않습니다.
- public repo workflow는 `main` branch를 production deploy branch로 사용하지 않습니다.
- production deploy가 필요하면 private 배포 경로를 사용합니다.

## 필요한 GitHub Actions secrets

공개 저장소에는 preview/build validation에 필요한 public Web Front 값만 둡니다.

| 이름 | 용도 |
| --- | --- |
| `CLOUDFLARE_ACCOUNT_ID` | Cloudflare Pages preview deploy |
| `CLOUDFLARE_API_TOKEN` | Cloudflare Pages preview deploy |
| `PUBLIC_APP_BASE_URL` | Web Front가 호출할 API base URL |
| `PUBLIC_SUPABASE_ANON_KEY` | public client anon key |

다음 항목은 이 공개 저장소에 두지 않습니다.

- Supabase service-role key
- OAuth client secret
- Worker runtime secret
- DB migration credential
- backend deploy token
- private repo identifier

## 검증 명령

```bash
npm ci
npm run check:numeric-literals
npm run lint
npm run typecheck
npm run test:unit
npm run test:integration
npm run test:regression
npm run build
git diff --check
```

Preview-only 경계 확인:

```bash
rg -n "production_branch|CF_PAGES_BRANCH|wrangler pages deploy|production-smoke|SMOKE_BASE_URL" .github docs scripts test
```

기대값:

- `.github/workflows/cloudflare-pages.yml`은 `preview-*` branch deploy만 사용합니다.
- `.github/workflows/cloudflare-pages.yml`에는 `production_branch` mutation이 없습니다.
- `.github/workflows/production-smoke.yml`은 없습니다.
- `scripts/deploy-cloudflare-pages.ps1`은 `preview-*` branch만 허용합니다.

## 운영 화면 확인 기준

이 공개 저장소의 preview는 production 웹 확인 수단이 아닙니다.

- preview는 PR/branch 검증용입니다.
- production 웹 반영 여부는 private 배포 경로의 release/CI evidence를 기준으로 확인합니다.
- public repo preview 결과와 production 상태를 동일하게 간주하지 않습니다.

## 장애 점검

| 증상 | 확인 위치 |
| --- | --- |
| preview deploy 실패 | `cloudflare-pages` workflow |
| build 실패 | `ci` workflow |
| production deploy 필요 | private deployment owner |
| production smoke 필요 | private deployment owner |
| API shape 불일치 | provider-side API contract owner |
| OAuth callback 실패 | provider-side auth/API owner |

## 관련 문서

- [MSA Service Ownership](MSA-Service-Ownership)
- [Architecture Overview](Architecture-Overview)
- [API Compatibility Policy](API-Compatibility-Policy)
- [Troubleshooting](Troubleshooting)
