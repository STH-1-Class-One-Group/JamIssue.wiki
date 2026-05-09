# JamIssue 1.2.2

## 릴리즈 메타

| 항목 | 값 |
| --- | --- |
| 상태 | 정식 릴리즈 |
| 릴리즈 날짜 | 2026-04-15 |
| 태그 | `release-v1.2.2` |
| 기준 commit | `3c91ed488b17ccea689dd2a699a55c966ff6585b` |
| GitHub Release | https://github.com/STH-1-Class-One-Group/JamIssue/releases/tag/release-v1.2.2 |
| 비교 기준 | `1.2.1 / b969a14c5878e1984c6cdcea58175b808301aae7..release-v1.2.2` |

## 요약

1.2.2는 코드 품질 게이트를 정식 도입하고 운영 문서를 현재 배포 구조에 맞게 정리한 안정화 릴리즈입니다.

## 사용자 관점 변화

- 사용자 기능 변화보다 운영 문서와 품질 게이트를 정리했습니다.
- README에 현재 운영 구조와 카카오 로그인 이후 필요한 Worker 환경 변수 항목을 반영했습니다.
- 로컬 검증 절차에 `npm run lint`를 공식 명령으로 포함했습니다.

## 운영/보안/품질 변화

- ESLint를 리포의 정식 코드 품질 게이트로 도입했습니다.
- 프론트엔드 CI 검증 흐름에 `lint` 단계를 추가했습니다.
- TypeScript 전환 이후 프론트, 스크립트, Worker, 테스트 코드를 같은 lint 기준으로 검사할 수 있게 했습니다.
- 운영 문서가 Pages + Worker + Supabase 구조와 smoke 검증 흐름 기준으로 맞춰졌습니다.

## 포함 PR / 커밋

| 구분 | 제목 | merge/tag SHA | 해결 이슈 |
| --- | --- | --- | --- |
| direct commit | Chore add ESLint gate and refresh README | `3c91ed4` | 해당 없음 |

## 검증 근거

- `npm run lint`
- `npm run typecheck`
- `npm run build`
- `npm run test:all`
- `python .tmp/check_utf8_integrity.py`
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
