# JamIssue 1.1.5

## 릴리즈 메타

| 항목 | 값 |
| --- | --- |
| 상태 | 정식 릴리즈 |
| 릴리즈 날짜 | 2026-04-14 |
| 태그 | `release-v1.1.5` |
| 기준 commit | `724d7886aa9cbb0fd2b60b76056d7cfffa95f8e5` |
| GitHub Release | https://github.com/STH-1-Class-One-Group/JamIssue/releases/tag/release-v1.1.5 |
| 비교 기준 | `1.1.4 / a542c0d5b7f9787ce14b5dd1ec0f2213cc2b9969..release-v1.1.5` |

## 요약

1.1.5는 프론트와 백엔드의 큰 조합 파일을 더 작은 경계로 나누고 이후 수정 영향 범위를 줄이기 위한 안정화 릴리즈입니다.

## 사용자 관점 변화

- 신규 사용자 기능보다 기존 동작 유지와 안정화에 집중했습니다.
- 리팩토링 과정에서 깨진 문구를 복구했습니다.
- 기존 사용자 동작과 화면 흐름이 유지되도록 회귀 테스트와 전체 테스트를 다시 통과시켰습니다.

## 운영/보안/품질 변화

- `repository_normalized`의 조회 책임을 추가 분리했습니다.
- 레거시 `repository.py`를 얇은 호환 레이어로 축소하고 legacy stamp 경로를 별도 repository로 분리했습니다.
- `useAppRouteState`를 auth query, map viewport, history state helper로 분리했습니다.
- `MyPagePanel`에서 settings section, tab content, panel prop type을 분리했습니다.
- `useAppStageProps`를 shell, map, page stage props로 분리했습니다.
- unreachable code를 제거하고 UTF-8 깨짐 검증 게이트를 추가했습니다.

## 포함 PR / 커밋

| 구분 | 제목 | merge/tag SHA | 해결 이슈 |
| --- | --- | --- | --- |
| PR #136 | Refactor repository normalized review queries | `8984faa` | 명시된 closing issue 없음 |
| PR #137 | Build pytest security bump | `1535ecf` | 명시된 closing issue 없음 |
| PR #138 | Refactor unreachable notification wrappers | `1bb0ab1` | 명시된 closing issue 없음 |
| PR #139 | Refactor legacy repository module retirement | `e0883e8` | 명시된 closing issue 없음 |
| PR #140 | Refactor app route state helpers | `6ca327f` | 명시된 closing issue 없음 |
| PR #141 | Refactor MyPagePanel section boundaries | `bf8f055` | 명시된 closing issue 없음 |
| PR #142 | Refactor app stage props by domain | `724d788` | 명시된 closing issue 없음 |

## 검증 근거

- `backend`, `frontend`, `build`, `deploy-pages`, `deploy-worker`, `deploy`, `smoke`, `protected-smoke` 성공
- `Analyze (python)`, `Analyze (javascript-typescript)` 성공

## 제외 범위

- 신규 사용자 기능 중심 업데이트 아님
- DB schema 변경 없음

## 관련 문서

- [릴리즈 노트 인덱스](Release-Notes)
- [배포 런북](Deploy-Runbook)
- [개발 가이드](Development-Guide)
- [리팩터 로드맵](Refactor-Roadmap)
- [API 호환성 정책](API-Compatibility-Policy)
