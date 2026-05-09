# JamIssue 1.2.5

## 릴리즈 메타

| 항목 | 값 |
| --- | --- |
| 상태 | 정식 릴리즈 |
| 릴리즈 날짜 | 2026-04-17 |
| 태그 | `release-v1.2.5` |
| 기준 commit | `1340a2acad15bacf443c92d0da374b8009c0ee5f` |
| GitHub Release | https://github.com/STH-1-Class-One-Group/JamIssue/releases/tag/release-v1.2.5 |
| 비교 기준 | `1.2.4 / e986c4d45b017c815b3d6ba795d3cc2bb6ba5f47..release-v1.2.5` |

## 요약

1.2.5는 상단 유틸리티 진입 구조와 모바일 화면 배치를 다듬은 패치 릴리즈입니다.

## 사용자 관점 변화

- 우측 상단 전역 유틸리티 영역에 설정 톱니바퀴 진입점을 다시 배치했습니다.
- 설정 메뉴 아래에 알람과 피드백을 한 단계 구조로 정리했습니다.
- 메뉴 순서는 알람에서 피드백 순으로 맞췄습니다.
- 상단 톱니바퀴 버튼 위치를 화면 경계에서 살짝 안쪽으로 조정했습니다.

## 운영/보안/품질 변화

- 알림 패널이 열릴 때 지도 상단 바나 NAVER 마크/컨트롤이 위로 튀어 보이던 레이어 충돌을 정리했습니다.
- 전역 알림 패널과 설정 메뉴의 z-index 및 배치를 조정했습니다.
- 알림/피드백 관련 일부 깨진 UTF-8 문자열과 라벨을 복구했습니다.
- 프론트 빌드 과정의 `esbuild spawn EPERM` 문제를 우회하도록 빌드 경로를 안정화했습니다.

## 포함 PR / 커밋

| 구분 | 제목 | merge/tag SHA | 해결 이슈 |
| --- | --- | --- | --- |
| PR #193 | fix: move alerts under settings and stabilize build | `5a11638` | 명시된 closing issue 없음 |
| PR #194 | fix: restore settings gear entry | `84f16d2` | 명시된 closing issue 없음 |
| PR #195 | fix: move settings menu back to top-right | `ead6edc` | 명시된 closing issue 없음 |
| PR #196 | fix: nudge top-right settings button inward | `1340a2a` | 명시된 closing issue 없음 |

## 검증 근거

- `backend`, `frontend`, `deploy-pages`, `deploy-worker`, `smoke`, `protected-smoke` 성공
- `Analyze (python)`, `Analyze (javascript-typescript)` 성공

## 제외 범위

- 새로운 기능 추가보다 모바일 사용감과 레이아웃 안정성 개선에 집중했습니다.
- DB schema 변경 없음

## 관련 문서

- [릴리즈 노트 인덱스](Release-Notes)
- [배포 런북](Deploy-Runbook)
- [개발 가이드](Development-Guide)
- [리팩터 로드맵](Refactor-Roadmap)
- [API 호환성 정책](API-Compatibility-Policy)
