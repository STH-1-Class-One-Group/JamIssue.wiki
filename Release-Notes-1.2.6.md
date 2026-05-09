# JamIssue 1.2.6

## 릴리즈 메타

| 항목 | 값 |
| --- | --- |
| 상태 | 정식 릴리즈 |
| 릴리즈 날짜 | 2026-04-29 |
| 태그 | `release-v1.2.6` |
| 기준 commit | `4da3cdba9243528d812af45f5198497be9700f5c` |
| GitHub Release | https://github.com/STH-1-Class-One-Group/JamIssue/releases/tag/release-v1.2.6 |
| 비교 기준 | `1.2.5 / 1340a2acad15bacf443c92d0da374b8009c0ee5f..release-v1.2.6` |

## 요약

1.2.6은 Cloudflare Worker를 운영 기준 백엔드로 명확히 하고 FastAPI fallback 경로의 보안/테스트 계약과 Worker 인증, 라우팅, 데이터 로딩 경계를 정리한 운영 백엔드 안정화 릴리즈입니다.

## 사용자 관점 변화

- 사용자-facing 기능 변화보다 운영 안정성 개선에 집중했습니다.
- Kakao/Naver REST OAuth 성공 경로는 유지했습니다.
- 외부 API path와 response shape는 유지했습니다.

## 운영/보안/품질 변화

- FastAPI JWT 디코딩 전 unsupported `crit` 헤더를 거부하도록 보안 회귀를 복구했습니다.
- `user_routes_normalized.py`의 실제 경로 로직을 repository 계층으로 이동하고 기존 파일은 호환 facade로 축소했습니다.
- repository 예외 계약을 `NotFound`, `Validation`, `Permission` 계열로 정리했습니다.
- Worker `index.ts`에서 base data loading, route dispatch, bootstrap 책임을 분리했습니다.
- Worker 세션 secret 누락 시 OAuth/session 발급을 503으로 차단했습니다.
- Worker TypeScript 소스가 긴 한 줄 blob으로 퇴행하지 않도록 품질 게이트를 추가했습니다.

## 포함 PR / 커밋

| 구분 | 제목 | merge/tag SHA | 해결 이슈 |
| --- | --- | --- | --- |
| PR #197 | fix: remove unused normalized repository imports | `c1b0221` | 명시된 closing issue 없음 |
| PR #198 | refactor: stabilize backend worker boundaries | `4da3cdb` | 명시된 closing issue 없음 |

## 검증 근거

- PR #198 merged
- main 배포 체크 통과
- `backend`, `frontend`, `deploy-pages`, `deploy-worker`, `smoke`, `protected-smoke` 성공
- CodeQL Python / JavaScript-TypeScript 분석 성공

## 제외 범위

- DB schema 변경 없음
- 사용자-facing copy 변경 없음
- Kakao/Naver REST OAuth 성공 경로 변경 없음

## 관련 문서

- [릴리즈 노트 인덱스](Release-Notes)
- [배포 런북](Deploy-Runbook)
- [개발 가이드](Development-Guide)
- [리팩터 로드맵](Refactor-Roadmap)
- [API 호환성 정책](API-Compatibility-Policy)
