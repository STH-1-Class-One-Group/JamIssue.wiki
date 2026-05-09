# JamIssue 1.2.1

## 릴리즈 메타

| 항목 | 값 |
| --- | --- |
| 상태 | 정식 릴리즈 |
| 릴리즈 날짜 | 2026-04-15 |
| 태그 | `release-v1.2.1` |
| 기준 commit | `b969a14c5878e1984c6cdcea58175b808301aae7` |
| GitHub Release | https://github.com/STH-1-Class-One-Group/JamIssue/releases/tag/release-v1.2.1 |
| 비교 기준 | `1.2.0 / 085f6d7ae0df0ce1fb4740851699cb33cbf672d0..release-v1.2.1` |

## 요약

1.2.1은 코드베이스 전반을 TypeScript로 전환하고 타입 검증 경로를 정식 빌드/검증 흐름에 포함한 안정화 릴리즈입니다.

## 사용자 관점 변화

- 사용자 기능 변화보다 내부 구현 기반을 정리했습니다.
- 실행 결과물은 기존과 동일한 JavaScript 런타임으로 배포됩니다.
- 리포에서 관리하는 소스 코드는 TypeScript 기준으로 통일했습니다.

## 운영/보안/품질 변화

- 프론트엔드, 운영 스크립트, Worker 소스를 TypeScript 기준으로 통일했습니다.
- 기존 JavaScript, MJS, CJS 기반 추적 소스 파일을 TypeScript로 전환했습니다.
- 스크립트 전용 TypeScript 설정과 Worker 전용 TypeScript 설정을 추가했습니다.
- Worker 코드의 임시 타입 우회 경로를 제거하고 실제 타입 검증이 통과하는 상태로 정리했습니다.
- UTF-8 무결성 검사도 기존 로컬 게이트 기준으로 계속 통과하도록 확인했습니다.

## 포함 PR / 커밋

| 구분 | 제목 | merge/tag SHA | 해결 이슈 |
| --- | --- | --- | --- |
| direct commit | Refactor full TypeScript migration | `b969a14` | 해당 없음 |

## 검증 근거

- `backend`, `frontend`, `build`, `deploy`, `deploy-pages`, `deploy-worker`, `smoke`, `protected-smoke` 성공
- `Analyze (python)`, `Analyze (javascript-typescript)` 성공

## 제외 범위

- 사용자-facing 기능 추가 없음
- DB schema 변경 없음

## 관련 문서

- [릴리즈 노트 인덱스](Release-Notes)
- [배포 런북](Deploy-Runbook)
- [개발 가이드](Development-Guide)
- [리팩터 로드맵](Refactor-Roadmap)
- [API 호환성 정책](API-Compatibility-Policy)
