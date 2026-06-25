# JamIssue 1.4.0-rc.1

상태: Prerelease / Release Candidate  
릴리즈 날짜: 2026-06-25  
태그: `release-v1.4.0-rc.1`  
기준 commit: `e643d42eaedd3c9cee471a95f6a05d1aea9d6175`  
GitHub Release: https://github.com/STH-1-Class-One-Group/JamIssue/releases/tag/release-v1.4.0-rc.1

## 요약

`1.4.0-rc.1`은 `release-v1.3.2` 이후 누적된 앱 전체 UI kit, 화면 리듬 현대화, drawer/sheet 정리, 계절 테마 토큰, KTO 지도/시트 안정화, My Page 활동 보기, 프로필 아바타 소비, QA/source-quality gate를 검증하기 위한 RC 릴리즈입니다.

이 릴리즈는 stable이 아니라 RC입니다. 운영 smoke와 실제 모바일 화면 확인 후 `release-v1.4.0` stable 승격 여부를 결정합니다.

## 주요 변경

- App-wide UI kit foundation 추가 및 screen rhythm 정리.
- My Page, Settings Drawer, Feed, Event, Course, Map Sheet, Tourism Sheet를 공통 UI rhythm으로 이전.
- 좌우 drawer shell, transient scrollbar, drawer section/card/list/form/action rhythm 정리.
- 계절 테마 semantic token 적용 및 visible hardcoding/source-quality gate 강화.
- KTO 관광정보 지도/시트 계약 소비, marker materialization, interaction response 보강.
- Profile avatar front consumption 및 author avatar fallback 흐름 반영.
- My Page 활동 리스트/달력 view shell 추가.
- GitHub AI findings 기반 unit test 품질 보강.
- Dependabot npm transitive dependency remediation 반영.
- release/traceability/docs/QA matrix 갱신.

## 포함된 대표 PR

| PR | 내용 |
| --- | --- |
| #619 | My Page activity calendar view shell |
| #679 | Drawer shell rhythm and transient scrollbar |
| #681 | AI findings test quality hardening |
| #689 | Drawer UI kit primitives |
| #699 | TSK-025 visual system audit baseline |
| #700 | App UI kit foundation |
| #701 | My Page and settings drawer UI kit migration |
| #702 | Feed modern rhythm migration |
| #703 | Event/Course list migration |
| #704 | Map sheet and Tourism sheet UI kit migration |
| #705 | App UI kit source-quality gates |
| #706 | TSK-025 docs traceability |
| #707 | TSK-025 post-merge evidence readback |

## 검증 상태

기준 commit `e643d42eaedd3c9cee471a95f6a05d1aea9d6175`의 main workflow readback:

- `ci`: pass
- `production-smoke`: pass
- `CodeQL`: pass
- `Analyze actions`: pass
- `Analyze javascript-typescript`: pass
- `Analyze python`: pass

로컬/PR 단계에서 반복 확인한 기준:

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

## 운영 확인 포인트

- 360/390/430px 모바일 viewport에서 AppCapsule, BottomNav, drawer, sheet hit target이 겹치지 않는지 확인.
- Feed/Event/Course/My/Map 화면이 동일 UI kit rhythm을 유지하는지 확인.
- KTO 관광정보 ON/OFF, filter, marker, InfoSheet interaction이 멈추지 않는지 확인.
- 좌우 drawer scroll, close, overlay click, toggle close가 정상인지 확인.
- seasonal theme forced mode와 production 기본 season에서 raw pink/gray UI가 다시 노출되지 않는지 확인.

## Stable 승격 조건

`release-v1.4.0` stable은 다음을 확인한 뒤 별도 태그로 발행합니다.

- RC 운영 smoke 성공.
- 실제 모바일 화면 주요 플로우 확인.
- blocker급 UI overlap/freeze 없음.
- GitHub issues에 남은 release blocker 없음.

## 관련 문서

- [Release Notes](Release-Notes)
- [UI/UX QA Matrix](UI-UX-QA-Matrix)
- [Season Theme QA and Operations](Season-Theme-QA-and-Operations)
- [Deploy Runbook](Deploy-Runbook)