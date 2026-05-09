# JamIssue 1.2.0

## 릴리즈 메타

| 항목 | 값 |
| --- | --- |
| 상태 | 정식 릴리즈 |
| 릴리즈 날짜 | 2026-04-15 |
| 태그 | `release-v1.2.0` |
| 기준 commit | `085f6d7ae0df0ce1fb4740851699cb33cbf672d0` |
| GitHub Release | https://github.com/STH-1-Class-One-Group/JamIssue/releases/tag/release-v1.2.0 |
| 비교 기준 | `1.1.5 / 724d7886aa9cbb0fd2b60b76056d7cfffa95f8e5..release-v1.2.0` |

## 요약

1.2.0은 카카오 로그인을 도입해 로그인 접근성을 확장한 기능 릴리즈입니다.

## 사용자 관점 변화

- 사용자는 네이버뿐 아니라 카카오 계정으로도 로그인할 수 있습니다.
- 카카오 인증 후 서비스로 정상 복귀할 수 있도록 callback 흐름을 연결했습니다.
- 카카오 로그인 직후 프로필 보완이 필요한 경우 마이페이지로 자연스럽게 이어지도록 정리했습니다.
- 기존 로그인 및 세션 흐름은 유지됩니다.

## 운영/보안/품질 변화

- 카카오 로그인 성공, 실패, 계정 연결 상태를 앱 내부에서 일관되게 처리하도록 정리했습니다.
- Worker 기반 인증 경로를 정리해 소셜 로그인 흐름의 유지보수성을 높였습니다.
- worker auth 모듈을 provider/session/social-user 경계로 분리했습니다.

## 포함 PR / 커밋

| 구분 | 제목 | merge/tag SHA | 해결 이슈 |
| --- | --- | --- | --- |
| PR #143 | feat: add kakao login to worker auth | `dd3c39f` | 명시된 closing issue 없음 |
| PR #144 | Refactor worker social auth flow | `085f6d7` | 명시된 closing issue 없음 |

## 검증 근거

- `backend`, `frontend`, `build`, `deploy`, `deploy-pages`, `deploy-worker`, `smoke`, `protected-smoke` 성공
- `Analyze (python)`, `Analyze (javascript-typescript)` 성공

## 제외 범위

- 기존 네이버 로그인 흐름 제거 없음
- DB schema 변경 여부는 당시 Release에 별도 미기록

## 관련 문서

- [릴리즈 노트 인덱스](Release-Notes)
- [배포 런북](Deploy-Runbook)
- [개발 가이드](Development-Guide)
- [리팩터 로드맵](Refactor-Roadmap)
- [API 호환성 정책](API-Compatibility-Policy)
