# Troubleshooting

## 배포가 안 보일 때
- GitHub Actions 워크플로 이름과 실제 배포 잡 이름을 구분해서 확인합니다.
- 운영 배포는 Cloudflare Pages / Worker 기준입니다.

## smoke 실패 시
- public smoke와 protected smoke를 구분해서 확인합니다.
- 인증/세션/권한 문제인지 먼저 분리합니다.

## 코드 품질 경고가 남을 때
- GitHub UI 경고와 실제 코드 문제를 구분합니다.
- stale finding인지 exact finding인지 먼저 확인합니다.

## UTF-8 깨짐 발생 시
- 깨진 문자열만 최소 범위로 복구합니다.
- 로컬 UTF-8 무결성 검사를 함께 통과시킵니다.
