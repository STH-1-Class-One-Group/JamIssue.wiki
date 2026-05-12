# JamIssue 1.2.11

## 릴리즈 메타

| 항목 | 값 |
| --- | --- |
| 상태 | 후보 |
| 릴리즈 날짜 | 미정 |
| 태그 | 미발행 |
| 기준 commit | `bfb636ae83ca2447030669d81e132a5cda4c1047` 이후 진행 중 |
| GitHub Release | 미발행 |
| Parent Issue | [#303](https://github.com/STH-1-Class-One-Group/JamIssue/issues/303) |

## 요약

`1.2.11`은 `1.2.10` 이후의 human-readable architecture hardening 후보입니다. 신규 사용자 기능이 아니라, interface-locality를 유지하면서 사람이 코드를 읽을 때 진입점과 내부 책임을 더 빨리 파악하게 만드는 구조 리팩터링입니다.

## 사용자 관점 변화

사용자가 직접 보는 화면, 문구, API 응답은 바꾸지 않았습니다.

이 후보의 효과는 운영자가 기능을 수정할 때 관련 코드를 더 빨리 찾고, 불필요한 구조 회귀를 gate로 막아 장기 유지보수 안정성을 높이는 데 있습니다.

## 운영/보안/품질 변화

- Worker domain 내부 구현은 public entrypoint 뒤로 숨겨 route/runtime 계층이 내부 파일명을 알지 않게 했습니다.
- `src/hooks` 루트 파일 수를 줄이고 app bootstrap, coordinator, route, stage props, tab loader 계열을 owner folder로 재배치했습니다.
- `festival-domain/mapper.ts`와 `review-interactions.ts`를 얇은 facade로 축소하고, 내부 구현을 업무 언어 기준 모듈로 나눴습니다.
- `architecture-readability-source-quality.test.ts`로 depth, hook sprawl, large file, import hotspot 기준선을 관리합니다.

## 포함 PR / 커밋

| PR | merge/tag SHA | 해결 이슈 |
| --- | --- | --- |
| [#309](https://github.com/STH-1-Class-One-Group/JamIssue/pull/309) | `4f72cc9fac577ff28a6e9896184ba8507d765e17` | [#304](https://github.com/STH-1-Class-One-Group/JamIssue/issues/304) |
| [#310](https://github.com/STH-1-Class-One-Group/JamIssue/pull/310) | `a2ca1376f081fd5a900e5b98977c44ad3d1491e6` | [#305](https://github.com/STH-1-Class-One-Group/JamIssue/issues/305) |
| [#311](https://github.com/STH-1-Class-One-Group/JamIssue/pull/311) | `1e43c298a381548637e3b27d3b3022dd240f3fab` | [#306](https://github.com/STH-1-Class-One-Group/JamIssue/issues/306) |
| [#312](https://github.com/STH-1-Class-One-Group/JamIssue/pull/312) | `bfb636ae83ca2447030669d81e132a5cda4c1047` | [#307](https://github.com/STH-1-Class-One-Group/JamIssue/issues/307) |
| TBD | TBD | [#308](https://github.com/STH-1-Class-One-Group/JamIssue/issues/308) |

## 검증 근거

- `npm.cmd run check:numeric-literals`
- `npm.cmd run lint`
- `npm.cmd run typecheck`
- `npm.cmd run test:unit`
- `npm.cmd run build`
- `git diff --check`
- UTF-8 integrity check
- PR별 CodeQL / CI checks 통과

## 제외 범위

- 신규 사용자 기능 추가 없음
- 사용자-facing copy 변경 없음
- 외부 API path / response shape 변경 없음
- DB schema 변경 없음
- Kakao/Naver OAuth 성공 경로 변경 없음
- FastAPI legacy root 정리와 브라우저 E2E 확장은 별도 후보로 분리

## 관련 문서

- [Refactor Roadmap](Refactor-Roadmap)
- [Development Guide](Development-Guide)
- [Release Notes 1.2.10](Release-Notes-1.2.10)
