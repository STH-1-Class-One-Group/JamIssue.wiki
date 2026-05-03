# 트러블슈팅

## 배포가 안 보일 때

GitHub Actions에 보이는 workflow 이름과 Cloudflare 실제 배포 시간은 다를 수 있습니다.

확인 순서:

1. GitHub Actions의 `deploy-pages`, `deploy-worker`, `smoke`, `protected-smoke` 실행 여부 확인
2. Cloudflare Pages/Worker 최근 배포 시간 확인
3. 문서-only 변경인지 코드 변경인지 확인
4. `[skip ci]`가 포함된 커밋인지 확인

## 문서-only 변경인데 배포가 돌 때

워크플로우 조건을 확인합니다.

- docs/wiki-only 변경인지
- path filter가 있는지
- `[skip ci]`가 반영되는지
- Pages 배포와 Worker 배포가 분리되어 있는지

## GitHub 로그인 UI가 뜰 때

자동화 작업에서는 브라우저 로그인이나 계정 선택 UI를 열지 않습니다.

권장 경로:

- `gh auth token`
- Git Credential Manager token
- GitHub REST API

## Markdown이 깨질 때

PowerShell에서 백틱은 escape 문자입니다.

증상:

- `` `refactor` ``가 `\refactor`처럼 깨짐
- 줄바꿈이 literal `\n`으로 들어감

대응:

- single-quoted here-string 사용
- REST patch 후 `\refactor`, literal `\n` 존재 여부 확인

## UTF-8이 깨질 때

확인할 것:

- 문서가 UTF-8로 저장됐는지
- PowerShell 출력 인코딩이 UTF-8인지
- 한글 본문을 잘못된 인코딩으로 재저장하지 않았는지
- wiki clone과 repo clone의 문서가 섞이지 않았는지

## 관련 문서

- [개발 가이드](Development-Guide)
- [배포 런북](Deploy-Runbook)
- [Refactor Agent Handoff](Refactor-Agent-Handoff)
