# UI/UX QA Matrix

JamIssue Web Front의 기대 동작을 `UIUX-###` ID로 관리합니다. UI/UX 관련 PR은 영향을 받는 ID와 테스트 근거를 반드시 남깁니다.

## 운영 규칙

| 항목 | 기준 |
| --- | --- |
| ID 형식 | `UIUX-###` |
| 단위 | 사용자가 체감하는 화면 동작 하나 |
| 자동화 기준 | unit, integration, regression, E2E 중 하나로 재현 가능하면 자동 테스트에 연결 |
| 수동 QA 기준 | iPhone Safari/WebView처럼 자동화가 불완전한 항목은 기기, 브라우저, 일시, 확인자를 기록 |
| 완료 기준 | 자동 테스트 또는 수동 QA 근거 없이 close 금지 |

## 기대 동작

| ID | 영역 | 기대 동작 | 자동 테스트 |
| --- | --- | --- | --- |
| `UIUX-001` | 앱 셸 | 헤더, 콘텐츠, 하단 탭이 겹치지 않고 shell flow에 배치된다. | `test/e2e/app-shell.spec.ts` |
| `UIUX-002` | 탭 전환 | 비지도 탭에서는 지도 배경이 노출되지 않는다. | `test/e2e/app-shell.spec.ts` |
| `UIUX-003` | 지도 레이아웃 | 헤더, 서브내비, 지도, 시트, Naver attribution이 서로 겹치지 않는다. | `test/e2e/app-shell.spec.ts` |
| `UIUX-004` | 장소 시트 | 시트는 `hidden / peek / half / full` 상태 계약을 유지한다. | `test/unit/map-sheet-state.test.ts` |
| `UIUX-006` | 행사 탭 | 행사 탭은 행사 콘텐츠만 표시하고 관광장소 세그먼트를 노출하지 않는다. | `test/e2e/event-tab.spec.ts` |
| `UIUX-009` | 모바일 키보드 | 리뷰 작성 focus 시 하단 탭과 드로워가 화면 중간으로 떠오르지 않는다. | `test/e2e/critical-ui-flow.spec.ts` |
| `UIUX-013` | 5탭 IA | 하단 탭은 `지도 / 행사 / 피드 / 코스 / 마이` 5개를 유지한다. | `test/e2e/app-shell.spec.ts` |
| `UIUX-015` | 앱 헤더 | 뒤로가기, 설정, 알림, 피드백 액션은 header slot에서 관리된다. | `test/e2e/app-shell.spec.ts` |
| `UIUX-016` | 서브내비 | 지도 필터와 보조 조작은 subNav flow에 배치된다. | `test/e2e/app-shell.spec.ts` |
| `UIUX-017` | Peek 시트 | Peek 시트는 하단 탭과 간격을 두고 floating card처럼 보인다. | `test/e2e/critical-ui-flow.spec.ts` |
| `UIUX-018` | Half/Full 시트 | Half/Full 시트에서는 하단 탭이 숨고 시트와 탭바가 겹치지 않는다. | `test/e2e/critical-ui-flow.spec.ts` |
| `UIUX-020` | 디자인 토큰 | shell, spacing, sheet, tabbar 값은 token/config 기준으로 관리된다. | `npm.cmd run check:numeric-literals` |
| `UIUX-021` | KTO 지도 레이어 | KTO 정보성 레이어는 기본 OFF이고 토글 시에만 조회한다. | `test/e2e/tourism-map-layer.spec.ts` |
| `UIUX-022` | KTO 정보 시트 | 비큐레이션 관광장소는 스탬프/후기 액션 없는 정보 시트로 표시된다. | `test/e2e/tourism-map-layer.spec.ts` |

## TSK-012 근거

| Child issue | PR | Merge SHA | 기대 동작 |
| --- | --- | --- | --- |
| [#405](https://github.com/STH-1-Class-One-Group/JamIssue/issues/405) | [#412](https://github.com/STH-1-Class-One-Group/JamIssue/pull/412) | `dc0c5027` | 기준선 |
| [#406](https://github.com/STH-1-Class-One-Group/JamIssue/issues/406) | [#413](https://github.com/STH-1-Class-One-Group/JamIssue/pull/413) | `edac1e31` | `UIUX-015` |
| [#407](https://github.com/STH-1-Class-One-Group/JamIssue/issues/407) | [#414](https://github.com/STH-1-Class-One-Group/JamIssue/pull/414) | `bcd1284` | `UIUX-016` |
| [#408](https://github.com/STH-1-Class-One-Group/JamIssue/issues/408) | [#415](https://github.com/STH-1-Class-One-Group/JamIssue/pull/415) | `3ee8f77` | `UIUX-006` |
| [#409](https://github.com/STH-1-Class-One-Group/JamIssue/issues/409) | [#416](https://github.com/STH-1-Class-One-Group/JamIssue/pull/416) | `b89b7fc` | `UIUX-021`, `UIUX-022` |
| [#410](https://github.com/STH-1-Class-One-Group/JamIssue/issues/410) | [#417](https://github.com/STH-1-Class-One-Group/JamIssue/pull/417) | `fa67c88` | offset cleanup |

## 관련 문서

- [2차 구현 명세](2차-구현-명세-‐-서브내비-헤더-통합-및-KTO-지도-통합)
- [UI/UX Redesign Traceability](UI-UX-Redesign-Traceability)
- [Release Notes 1.3.3](Release-Notes-1.3.3)
