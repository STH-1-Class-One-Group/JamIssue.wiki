# UI/UX Redesign Traceability

Scope-ID: `TSK-012`
Parent Issue: [#404](https://github.com/STH-1-Class-One-Group/JamIssue/issues/404)
Release candidate: [1.3.3](Release-Notes-1.3.3)

## 요약

TSK-012는 2차 구현 명세인 `서브내비 헤더 통합 및 KTO 지도 통합`을 Web Front에 반영한 작업 묶음입니다.

## 구현 범위

| 영역 | 결정 |
| --- | --- |
| App shell | header, subNav, content, bottomNav slot 구조 |
| Header | 뒤로가기, 설정, 알림, 피드백 액션을 header slot으로 통합 |
| SubNav | 지도 필터와 보조 조작을 flow 영역으로 이동 |
| EventTab | festival-only |
| KTO | 지도 탭의 선택형 정보 레이어로 이동, 기본 OFF |
| CSS | legacy absolute/fixed offset과 무효화된 override 제거 |

## 구현 PR

| Child issue | Branch | PR | Merge SHA | 내용 |
| --- | --- | --- | --- | --- |
| [#405](https://github.com/STH-1-Class-One-Group/JamIssue/issues/405) | `second-uiux-audit-baseline` | [#412](https://github.com/STH-1-Class-One-Group/JamIssue/pull/412) | `dc0c5027` | 기준선 audit |
| [#406](https://github.com/STH-1-Class-One-Group/JamIssue/issues/406) | `app-header-slot-integration` | [#413](https://github.com/STH-1-Class-One-Group/JamIssue/pull/413) | `edac1e31` | AppHeader slot 통합 |
| [#407](https://github.com/STH-1-Class-One-Group/JamIssue/issues/407) | `app-shell-subnav-grid-layout` | [#414](https://github.com/STH-1-Class-One-Group/JamIssue/pull/414) | `bcd1284` | AppShell subNav grid flow |
| [#408](https://github.com/STH-1-Class-One-Group/JamIssue/issues/408) | `event-tab-festival-only-cleanup` | [#415](https://github.com/STH-1-Class-One-Group/JamIssue/pull/415) | `3ee8f77` | EventTab festival-only |
| [#409](https://github.com/STH-1-Class-One-Group/JamIssue/issues/409) | `kto-tourism-map-layer-infosheet` | [#416](https://github.com/STH-1-Class-One-Group/JamIssue/pull/416) | `b89b7fc` | KTO 지도 레이어와 정보 시트 |
| [#410](https://github.com/STH-1-Class-One-Group/JamIssue/issues/410) | `app-shell-css-offset-cleanup` | [#417](https://github.com/STH-1-Class-One-Group/JamIssue/pull/417) | `fa67c88` | CSS offset cleanup |
| [#411](https://github.com/STH-1-Class-One-Group/JamIssue/issues/411) | `second-uiux-traceability-docs` | TBD | TBD | repo/Wiki 추적성 문서 |

## 검증 기준

```powershell
npm.cmd run check:numeric-literals
npm.cmd run lint
npm.cmd run typecheck
npm.cmd run test:unit
npm.cmd run test:integration
npm.cmd run test:regression
npm.cmd run test:e2e
npm.cmd run build
git diff --check
```

문서 PR은 UTF-8 strict read, Wiki link readback, issue evidence update를 추가 확인합니다.

## 제외 범위

- Backend provider contract 변경
- DB schema 변경
- OAuth 성공 경로 변경
- KTO/OpenAPI 브라우저 직접 호출
- 사용자-facing copy 스타일 정리

## 관련 문서

- [UI/UX QA Matrix](UI-UX-QA-Matrix)
- [Release Notes 1.3.3](Release-Notes-1.3.3)
- [MSA Service Ownership](MSA-Service-Ownership)
- [API Compatibility Policy](API-Compatibility-Policy)
