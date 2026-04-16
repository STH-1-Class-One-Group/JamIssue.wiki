# Troubleshooting

## 배포가 안 보일 때
- GitHub Actions 워크플로 이름과 실제 배포 잡 이름을 구분해서 확인합니다.
- 운영 배포는 Cloudflare Pages / Worker 기준입니다.
- `main` 반영 후에는 `deploy-pages`, `deploy-worker`, `smoke`, `protected-smoke`까지 봅니다.

## smoke 실패 시
- public smoke와 protected smoke를 구분해서 확인합니다.
- 인증/세션/권한 문제인지 먼저 분리합니다.

## 코드 품질 경고가 남을 때
- GitHub UI 경고와 실제 코드 문제를 구분합니다.
- stale finding인지 exact finding인지 먼저 확인합니다.

## 문서-only 변경인데 배포가 돌 때
- `[skip ci]` 적용 여부를 확인합니다.
- GitHub Pages legacy 배포가 꺼져 있는지 확인합니다.

## UTF-8 깨짐 발생 시
- 깨진 문자열만 최소 범위로 복구합니다.
- 로컬 UTF-8 무결성 검사를 함께 통과시킵니다.

## 로그인 제공자 문제
- provider client id / secret 누락 여부
- callback URL 일치 여부
- Worker 환경 변수 반영 여부를 먼저 봅니다.
