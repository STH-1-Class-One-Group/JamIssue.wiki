# JamIssue 1.1.2

## 릴리즈 메타

| 항목 | 값 |
| --- | --- |
| 상태 | 정식 릴리즈 |
| 릴리즈 날짜 | 2026-04-12 |
| 태그 | `release-v1.1.2` |
| 기준 commit | `f496345109c4695c65f18aca55778eed598f012a` |
| GitHub Release | https://github.com/STH-1-Class-One-Group/JamIssue/releases/tag/release-v1.1.2 |
| 비교 기준 | `1.1.0 / 78c4759758249a60bd76a83d630d51efbbbf35cc..release-v1.1.2` |

## 요약

1.1.2는 보안 패치와 운영 안정화에 집중한 업데이트입니다.

## 사용자 관점 변화

- 사용자-facing 기능 추가보다 보안 패치와 배포 안정화에 집중했습니다.
- 서비스 사용 흐름은 유지했습니다.

## 운영/보안/품질 변화

- `PyJWT`를 최신 보안 패치 버전으로 업데이트했습니다.
- `cryptography`를 최신 보안 패치 버전으로 업데이트했습니다.
- `python-multipart`를 최신 보안 패치 버전으로 업데이트했습니다.
- `vitest`와 lockfile을 갱신해 `vite` 관련 개발 환경 보안 경고를 정리했습니다.
- Dependabot 기준 open security alert 0 상태를 확인했습니다.
- GitHub Actions의 Node.js 20 deprecation 경고를 해소했습니다.

## 포함 PR / 커밋

| 구분 | 제목 | merge/tag SHA | 해결 이슈 |
| --- | --- | --- | --- |
| PR #114 | Bump PyJWT for security fix | `205c285` | 명시된 closing issue 없음 |
| PR #115 | Upgrade GitHub Actions Node runtime to 22 | `2bbd9b6` | 명시된 closing issue 없음 |
| PR #116 | Bump cryptography for security fixes | `2d4a3f9` | 명시된 closing issue 없음 |
| PR #117 | Build python-multipart for security fix | `f2a19a5` | 명시된 closing issue 없음 |
| PR #118 | Build Vitest to clear Vite advisories | `f496345` | 명시된 closing issue 없음 |

## 검증 근거

- `backend`, `frontend`, `build`, `deploy-pages`, `deploy-worker`, `deploy`, `smoke`, `protected-smoke` 성공
- `Analyze (python)`, `Analyze (javascript-typescript)` 성공

## 제외 범위

- 신규 사용자 기능 추가 없음
- DB schema 변경 없음

## 관련 문서

- [릴리즈 노트 인덱스](Release-Notes)
- [배포 런북](Deploy-Runbook)
- [개발 가이드](Development-Guide)
- [리팩터 로드맵](Refactor-Roadmap)
- [API 호환성 정책](API-Compatibility-Policy)
