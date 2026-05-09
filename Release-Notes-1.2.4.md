# JamIssue 1.2.4

## 릴리즈 메타

| 항목 | 값 |
| --- | --- |
| 상태 | 정식 릴리즈 |
| 릴리즈 날짜 | 2026-04-17 |
| 태그 | `release-v1.2.4` |
| 기준 commit | `e986c4d45b017c815b3d6ba795d3cc2bb6ba5f47` |
| GitHub Release | https://github.com/STH-1-Class-One-Group/JamIssue/releases/tag/release-v1.2.4 |
| 비교 기준 | `1.2.3 / 5b88096095748402c5de6438faaab8bcd2984d90..release-v1.2.4` |

## 요약

1.2.4는 1.2.3까지 이어진 리팩토링 흐름을 마무리하면서 결합도와 혼합 책임을 더 줄인 구조 리팩토링 릴리즈입니다.

## 사용자 관점 변화

- 신규 사용자 기능보다는 구조 품질과 유지보수성 개선에 집중했습니다.
- 기존 import 표면은 가능한 한 유지해 사용자 동작과 외부 호출 흐름이 흔들리지 않도록 했습니다.
- UTF-8 깨짐이 남아 있던 공공 행사 및 부트스트랩 경로 문자열을 복구했습니다.

## 운영/보안/품질 변화

- 백엔드 API 계약을 도메인별 모델 모듈로 분리했습니다.
- 공공 행사 처리 경로를 import, matching, banner assembly 단위로 분리했습니다.
- 프론트 부트스트랩 효과를 session bootstrap과 festival bootstrap 책임으로 나눴습니다.
- SQLAlchemy ORM 모델 선언을 auth, public-data, content, route 도메인으로 분리했습니다.
- 샘플 장소 데이터 생성 스크립트를 parse, derive, SQL emit 단계로 분리했습니다.
- 남아 있던 coordinator/facade indirection 일부를 제거했습니다.

## 포함 PR / 커밋

| 구분 | 제목 | merge/tag SHA | 해결 이슈 |
| --- | --- | --- | --- |
| PR #186 | ci: accelerate node builds with ghcr cache | `e6cf23b` | 명시된 closing issue 없음 |
| PR #187 | refactor: split api models by domain | `a5c5dd6` | 명시된 closing issue 없음 |
| PR #188 | refactor: split public event service responsibilities | `9d22e51` | 명시된 closing issue 없음 |
| PR #189 | refactor: split bootstrap effect responsibilities | `0be0e3e` | 명시된 closing issue 없음 |
| PR #190 | refactor: split orm models by domain | `166e715` | 명시된 closing issue 없음 |
| PR #191 | refactor: split sample place generator responsibilities | `ea31fd6` | 명시된 closing issue 없음 |
| PR #192 | refactor: remove residual coordinator and facade indirection | `e986c4d` | 명시된 closing issue 없음 |

## 검증 근거

- `backend`, `frontend`, `deploy-pages`, `deploy-worker`, `smoke`, `protected-smoke` 성공
- `Analyze (python)`, `Analyze (javascript-typescript)` 성공

## 제외 범위

- 대규모 신규 기능 추가 없음
- DB schema 변경 없음

## 관련 문서

- [릴리즈 노트 인덱스](Release-Notes)
- [배포 런북](Deploy-Runbook)
- [개발 가이드](Development-Guide)
- [리팩터 로드맵](Refactor-Roadmap)
- [API 호환성 정책](API-Compatibility-Policy)
