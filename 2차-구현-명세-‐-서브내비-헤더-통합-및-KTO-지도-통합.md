# JAM ISSUE UI/UX 2차 구현 명세 — 서브내비 레이어 분리 & 헤더 통합

작성일: 2026-06-12
대상 저장소: `STH-1-Class-One-Group/JamIssue` (main)
선행 문서: `JAM_ISSUE_UIUX_개편안.docx` (1차 구현 검토 완료)

## 0. 배경 및 목표

1차 구현(`refinements.css`, AppShell/BottomNav/mapSheetState 등)에서 디자인 토큰, 5탭 바텀내비, 바텀시트 Peek/Full 간격 등은 반영되었으나, 원안의 핵심 구조 변경 두 가지가 빠져 있다.

1. **서브 내비게이션(필터 칩 영역)이 지도 위에 절대좌표로 겹쳐 떠 있음** — 별도 레이어(48px 고정 바)로 분리되지 않음
2. **헤더가 풀와이드 56px 바 + 뒤로가기 슬롯 통합 구조가 아님** — 현재 `.map-stage__brand--row`는 좌측 정렬된 카드형 브랜드 블록이고, 뒤로가기 버튼은 `.app-back-button`으로 화면 위에 따로 떠 있음

이번 2차 구현의 목표는 **5단 앱 셸(상태바 세이프에어리어 / 헤더 56px / 서브내비 48px / 콘텐츠 / 탭바)** 구조를 실제 레이아웃 흐름(flow)으로 만드는 것이다. 색감(핑크 #FF6B81 계열, 파스텔)과 1차 구현에서 추가된 토큰(`--map-sheet-*`, `--type-*`, `--role-*`)은 그대로 유지한다.

---

## 1. 서브 내비게이션 레이어 분리

### 현재 상태
- `.map-stage__header` / `.map-filter-strip`이 `position: absolute`로 지도 위에 겹쳐짐 (`z-index: 4`)
- 화면 크기·스크롤에 따라 지도 콘텐츠와 겹침/가림 문제 발생 가능
- 필터 칩 행(`.map-filter-strip .chip-row`)은 가로 스크롤 처리되어 있으나, 시각적으로 지도와 분리되지 않음

### 목표 구조
```
AppShell
 ├─ status-safe-area (기존 유지)
 ├─ app-header (56px, 풀와이드)         ← 2번 항목
 ├─ sub-nav (48px, 풀와이드, flow)       ← 신규
 ├─ content-area (남은 높이, 지도/리스트)
 └─ bottom-tab-bar (56px + safe-area)
```

### 변경 사항
- `AppShell.tsx`에 `sub-nav` 슬롯 추가 (현재 5-슬롯 구조에 슬롯 1개 추가, 총 6슬롯)
  - 슬롯은 `MapTabStage`, `EventTab`, `FeedTab`, `CourseTab` 등에서 필터/탭 UI를 렌더링할 때 사용
  - 슬롯이 비어있는 화면(예: 마이페이지)에서는 슬롯 자체를 렌더링하지 않고 콘텐츠 영역이 48px만큼 늘어나야 함 (조건부 grid-row)
- CSS: `.app-shell` 레이아웃을 `display: grid`로 전환
  ```css
  .app-shell {
    display: grid;
    grid-template-rows:
      var(--app-header-height, 56px)
      [sub-nav 있을 때만] var(--sub-nav-height, 48px)
      1fr
      var(--bottom-nav-offset);
  }
  .app-shell--no-subnav {
    grid-template-rows: var(--app-header-height, 56px) 1fr var(--bottom-nav-offset);
  }
  ```
- `.map-filter-strip`을 `position: absolute` → `position: relative`로 전환, 풀와이드 배경(`rgba(255,252,249,0.96)`) 흰 바 형태로 변경
  - 기존 `top: 74px~122px` 류의 절대 좌표 규칙(여러 미디어쿼리에 누적된 값들)은 전부 제거
  - 칩 행(`chip-row`)의 가로 스크롤, `scrollbar-width: none` 처리는 유지
- `.map-surface-frame`(지도 영역)의 `inset` 절대좌표 값도 grid 레이아웃 도입에 맞춰 재계산 필요 — 현재 `inset: 126px ... calc(340px + safe-area) ...` 형태의 하드코딩된 값들은 헤더(56px)+서브내비(48px) 높이를 그리드가 자동 계산하도록 바꾸면서 제거

### 영향 범위 (수정 필요 파일 추정)
- `src/components/app-shell/AppShell.tsx`
- `src/styles/refinements.css` (또는 신규 `src/styles/app-shell.css`로 분리 권장 — `!important` 누적 방식 지양)
- `src/index.css` 중 `.map-stage__header`, `.map-filter-strip`, `.map-surface-frame`, `.page-stage`, `.page-panel` 관련 규칙
- 지도 외 탭(`EventTab.tsx`, `FeedTab.tsx`, `CourseTab.tsx`)에서 필터/탭 UI를 sub-nav 슬롯으로 이동

---

## 2. 헤더 통합 (풀와이드 56px + 뒤로가기 슬롯)

### 현재 상태
- `.map-stage__brand--row` (로고+카피)가 좌측에 카드 형태(`max-width`, `border-radius: 24px`, 그림자)로 떠 있음 — 풀와이드 아님
- 설정/알림 아이콘(`.global-settings-menu`, `.notification-bell`, `.feedback-button`)은 `phone-shell__utility-slot`을 통해 화면 우상단에 절대좌표로 별도 배치
- 뒤로가기 버튼(`.app-back-button`)은 `position: fixed`, 드래그 가능한 별도 플로팅 원형 버튼으로 화면 위 자유 위치에 존재 — 헤더와 무관

### 목표 구조 (After 다이어그램 기준)
- 헤더를 **풀와이드 56px 바**로: `[뒤로가기 슬롯(좌측 26px circle, 조건부)] [타이틀/브랜드] [우측 액션 슬롯(설정/알림)]`
- `canNavigateBack`이 true인 화면에서만 좌측에 뒤로가기 아이콘 표시, 그 외엔 브랜드 로고가 좌측부터 시작
- 우측 유틸리티(`GlobalSettingsMenu`, `NotificationBell`, `FeedbackButton`)는 헤더 바 내부의 flex 아이템으로 통합 — 더 이상 `position: absolute` 절대좌표 슬롯 아님

### 변경 사항
- `AppShell.tsx`
  - 기존 `phone-shell__status-slot`, `phone-shell__utility-slot`, 별도 `FloatingBackButton` 오버레이 슬롯을 하나의 `app-header` 슬롯으로 통합
  - `app-header` 내부 구조: `<header class="app-header"> <div class="app-header__leading">{canNavigateBack ? <BackButton/> : <Brand/>}</div> <div class="app-header__title">...</div> <div class="app-header__actions"><GlobalSettingsMenu/><NotificationBell/><FeedbackButton/></div> </header>`
- CSS
  ```css
  .app-header {
    height: 56px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 10px;
    padding: 0 var(--app-shell-safe-x);
    background: rgba(255, 252, 249, 0.96);
    border-bottom: 1px solid var(--border-subtle, #ECE7E4);
  }
  .app-header__leading { display: flex; align-items: center; gap: 8px; min-width: 0; }
  .app-header__actions { display: flex; align-items: center; gap: var(--utility-gap); flex: 0 0 auto; }
  ```
  - `.map-stage__brand--row`의 카드형 배경/그림자/`border-radius` 제거 — 헤더 배경에 흡수
  - `.app-back-button`의 `position: fixed` + 드래그 로직 제거, 헤더 좌측 슬롯의 일반 버튼으로 전환 (간단한 `<button onClick={goBack}>←</button>`)
- `mapSheetState.ts` / `MapStageSheets.tsx`는 헤더 변경과 무관하므로 영향 없음 — 단, 헤더가 풀와이드 56px로 고정되면서 `.map-surface-frame`, `.place-drawer` 등의 상단 기준점(top offset)이 1번 항목의 grid 레이아웃과 함께 재계산됨

### 영향 범위 (수정 필요 파일 추정)
- `src/components/app-shell/AppShell.tsx`
- `src/components/GlobalSettingsMenu.tsx`, 알림/피드백 버튼 컴포넌트
- `src/components/FloatingBackButton.tsx` → 헤더 내부 컴포넌트로 전환 또는 제거
- `src/styles/refinements.css`, `src/index.css` 내 `.phone-shell__status-slot`, `.phone-shell__utility-slot`, `.map-stage__brand*`, `.app-back-button`, `.global-settings-menu*`, `.notification-bell`, `.feedback-button` 관련 규칙

---

## 3. KTO 관광 API 콘텐츠 — 지도 화면 통합 (curated/정보성 구분 표시)

> **⚠️ Wiki 기존 합의와의 차이점**
> `KTO Tourism Contract Consumption` 위키는 두 가지를 명시한다: (1) "KTO tourism cards are not mixed into the curated map screen", (2) KTO 장소는 `행사` 탭의 `행사/관광장소` 세그먼트로 노출한다.
> **이번 요구사항은 이 합의를 모두 변경한다**:
> - `행사` 탭은 **행사 콘텐츠만** 유지한다 (`관광장소` 세그먼트 없음 — 기존 행사 탭 구조 변경 없음)
> - KTO 장소(`/api/tourism/places`)는 **지도 화면에 통합 렌더링**하되, **curated 여부에 따라 표현 방식을 구분**한다 (아래 3-1 참조)
>
> 이 변경은 `ClarusIubar/JamIssue_admin` 위키의 "Source Of Truth"/계약 문서 담당자와 합의 갱신이 필요하다 — 단, Front가 호출하는 엔드포인트(`/api/tourism/places`)와 응답 스키마는 그대로이므로 **계약(contract) 자체는 변경되지 않고, Front의 렌더링 정책만 변경**된다.

### 3-1. 지도 화면에서의 차등 표현

| 구분 | curated 장소 (`isCurated: true`) | KTO 정보성 장소 (`isCurated: false`) |
| --- | --- | --- |
| 데이터 소스 | `kto_place_map_link` 매핑된 항목 | `/api/tourism/places` 전체 중 미매핑 항목 |
| 지도 마커 스타일 | 기존 핑크(#FF6B81 계열) 강조 마커 (변경 없음) | 보조 스타일 마커 — 동일 형태이나 채도/색을 낮춘 버전(예: 핑크 50% 톤 또는 아웃라인만) 또는 작은 정보 아이콘(ⓘ) 배지 추가. 신규 디자인 토큰 `--pin-info` 정의 필요 |
| 탭 시 동작 | 기존 "장소 시트" 오픈 (Screen Spec 5번 기준): 방문/스탬프 상태, 후기 작성, 후기 목록 포함 | **별도의 "정보 시트"**(신규, 더 가벼운 컴포넌트) 오픈: 장소명, 구/요약, 카테고리 badge, KTO 제공 설명/주소/외부링크까지만. 스탬프·후기 관련 UI 전혀 없음 |
| 피드/스탬프 연동 | 있음 (기존 그대로) | 없음 — 순수 정보 전달 목적 |
| 필터/토글 | 기존 카테고리 필터에 포함 | 지도 서브내비(48px)에 **"관광정보 표시" on/off 토글** 추가 — 기본값은 ON/OFF 중 택1 결정 필요 (기본 OFF 권장: 초기 화면이 curated 중심을 유지하면서, 필요 시 KTO 핀을 추가로 켜는 방식) |

### 3-2. 정보 시트(Info Sheet) 신규 컴포넌트

- 기존 `PlaceDrawer`/장소 시트와 구조는 유사하되, 스탬프 버튼·후기 영역을 제거한 축약형
- 표시 항목: 장소명, 카테고리 badge, 구 위치, KTO 설명(`TourismPlaceItem`의 설명 필드), 주소, 외부 링크(있는 경우)
- `isCurated: false` 항목이 추후 `curatedPlace` 매핑이 생기면(KTO ⇄ 운영 매핑은 admin 측 작업) 자동으로 일반 장소 시트로 전환되어야 함 — 이는 `isCurated` 플래그만 보고 시트 컴포넌트를 분기하면 자연히 충족됨

### 배경 (Wiki: KTO Tourism Contract Consumption, PR #391 / typescript-coverage-95)

- Worker가 제공하는 신규 엔드포인트: `GET /api/tourism/places` (필터: `category`, `district`, `ktoContentTypeId`, `ktoFacet`, `limit` 기본 50 최대 100)
- 응답 형태:
  ```ts
  type TourismPlacesResponse = {
    sourceReady: boolean;
    sourceName: string;
    importedAt: string | null;
    facets: TourismFacets;
    items: TourismPlaceItem[];
  };
  ```
- `isCurated`는 Front가 별도로 저장하는 값이 아니라 `kto_place_map_link` 존재 여부로 계산되어 내려옴. 링크가 없으면 `{ "isCurated": false, "curatedPlace": null }`, 있으면 `curatedPlace`에 지도 위치 id/slug/name만 안전하게 노출됨.
- Front는 `/api/tourism/places`, `/api/festivals`, `/api/banner/events`만 호출 가능. KTO/OpenAPI·Supabase 직접 호출이나 admin import/sync 동작은 금지.
- 기존 `/api/festivals -> FestivalCard[]`, `/api/banner/events -> PublicEventBannerResponse`는 그대로 유지(`sync_status = stale` 행 제외).

### 현재 상태

- 현재 화면(지도 탭 등)은 **curated 콘텐츠만** 렌더링 — `kto_place_map_link`가 있는, 즉 운영진이 지도에 매핑해둔 장소/행사만 노출됨
- KTO 원본 데이터 중 curated되지 않은 나머지(`isCurated: false`) 항목은 현재 어디에도 렌더링되지 않음

### 목표 구조

- **기존 5탭(`지도/행사/피드/코스/마이`) 구조는 유지** — 별도의 신규 최상위 탭이나 행사 탭 내부 세그먼트를 추가하지 않음
- KTO 장소 데이터(`/api/tourism/places`)는 **지도 화면의 마커 레이어**로만 노출 — 1번 항목에서 만든 지도 화면 서브내비(48px)에 "관광정보 표시" on/off 토글을 두고, 켜면 `isCurated: false` 항목이 보조 스타일 마커(`--pin-info`)로 추가 표시됨 (3-1, 3-2 참조)
- `sourceReady: false`이거나 `items`가 비어있을 때는 토글을 켜도 "관광 데이터 준비 중" 형태의 빈 상태(empty state) 안내만 표시.

### 변경 사항 (영향 범위)

- 신규: `TourismPlacesLayer.tsx` (가칭) — `/api/tourism/places` 호출, `category`/`district`/`ktoContentTypeId`/`ktoFacet` 필터를 `facets` 응답 기반으로 구성, 지도 위 마커 레이어로 렌더링
- 신규 또는 공용 어댑터: `TourismPlaceItem -> MapPinProps` 매핑 함수 — 기존 지도 핀 컴포넌트(Screen Spec 5번 카드 시각 언어 기준) 재사용
- API 클라이언트: `src/lib/api/tourism.ts`(가칭)에 `getTourismPlaces(params)` 추가, base는 `https://api.daejeon.jamissue.com`
- **지도 탭 변경** (3-1, 3-2 반영):
  - `MapTabStage`(또는 지도 마커 렌더링 컴포넌트)에 `/api/tourism/places` 데이터를 추가 레이어로 fetch/렌더링
  - `isCurated` 값에 따라 마커 스타일 분기 — 신규 토큰 `--pin-info` (또는 `--pin-info-bg`/`--pin-info-border`) 추가, 핑크 계열 톤 다운 버전으로 정의
  - 신규 `InfoSheet.tsx` (가칭) — 기존 `PlaceDrawer`/장소 시트 대비 스탬프·후기 UI를 제거한 축약형, `isCurated: false` 항목 탭 시 오픈
  - 지도 화면 서브내비(48px)에 "관광정보 표시" on/off 토글 추가 (기본값 OFF 권장 — 3-1 표 참고)
  - 기존 장소 시트 오픈 로직에 `isCurated` 분기 추가: `true` → 기존 장소 시트, `false` → `InfoSheet`
- `행사` 탭, 피드 탭, 코스 탭, 마이 탭은 이번 항목과 무관 — 기존 구조/렌더링 경로 변경 없음 (행사 탭은 행사 콘텐츠만 유지)

### 우선순위 내 위치

- 본 항목은 1번(서브내비 레이어 분리)이 선행되어야 의존 가능 — 지도 화면 서브내비 슬롯이 존재해야 "관광정보 표시" 토글을 배치할 수 있음. 따라서 1·2번 완료 후 착수.

---

## 4. 작업 우선순위 및 순서 (권장)

1. **헤더 통합 (2번)**부터 진행 — 모든 화면(지도/행사/피드/코스/마이) 상단에 공통 적용되는 변경이라 먼저 고정되어야 서브내비/콘텐츠 높이 계산이 안정됨
2. **서브내비 레이어 분리 (1번)** — 지도/행사/피드/코스 탭에 순차 적용. 마이페이지처럼 서브내비가 없는 화면은 `app-shell--no-subnav` 변형 확인
3. **KTO 관광장소 지도 통합 (3번)** — 지도 서브내비에 "관광정보 표시" 토글 추가, `/api/tourism/places` 연동, curated/정보성 마커·시트 분기
4. 세 변경 이후 `.map-surface-frame`, `.place-drawer--*`, `.page-panel` 등의 절대좌표/inset 값을 grid 기준으로 일괄 정리
5. 기존 `refinements.css`의 날짜별 `!important` 패치 중 위 변경으로 무효화되는 규칙(예: 누적된 `.map-stage__header`/`.map-filter-strip` top 좌표들) 삭제 — 데드 코드 정리

## 5. 검증 기준 (완료 정의)

- [ ] 모든 화면에서 헤더가 풀와이드 56px 바로 보이고, 뒤로가기 화면에서는 좌측에 인라인 뒤로가기 아이콘이 표시됨 (플로팅 버튼 없음)
- [ ] 지도/행사/피드/코스 탭에서 필터·서브탭 UI가 헤더 아래 별도의 48px 풀와이드 바로 표시되고, 지도/리스트 콘텐츠와 겹치지 않음
- [ ] 마이페이지 등 서브내비가 없는 화면에서는 콘텐츠 영역이 48px만큼 더 넓게 표시됨
- [ ] 행사 탭은 행사 콘텐츠만 표시되고, `관광장소` 등 KTO 관련 세그먼트가 추가되지 않음 (기존 구조 유지)
- [ ] 지도 화면에서 "관광정보 표시" 토글 ON 시 `isCurated: false` KTO 장소가 보조 스타일 마커(`--pin-info`)로 표시됨
- [ ] 지도에서 curated 마커 탭 시 기존 장소 시트(스탬프/후기 포함), KTO 정보성 마커 탭 시 `InfoSheet`(스탬프/후기 없음)가 열림
- [ ] `sourceReady: false`/빈 목록일 때 빈 상태 UI가 표시됨
- [ ] Front가 `/api/tourism/places`, `/api/festivals`, `/api/banner/events` 외 엔드포인트(KTO/OpenAPI, Supabase 직접 등)를 호출하지 않음
- [ ] 바텀시트(Peek/Half/Full)와 탭바 간 12px 간격(`--map-sheet-tab-gap`)이 유지됨 (1차 구현 결과 유지)
- [ ] 핑크(#FF6B81 계열)/파스텔 색감, 1차 구현 타이포 토큰(`--type-*`) 유지
- [ ] 360px~430px 폭에서 헤더/서브내비/콘텐츠/탭바 4영역이 겹침 없이 모두 보임 (실기기 또는 Chrome 반응형 모드 360px, 390px, 430px 3종 확인)

## 6. 참고

- `half` 바텀시트 상태(`--map-sheet-half-height: 50%`)는 `resolveMapSheetState()`에서 미사용 상태로 1차에서 확인됨. 이번 작업과 직접 관련은 없으나, 4단계 상태머신을 완성하려면 별도 티켓으로 처리 권장.
- KTO 관광장소 연동(PR #391)은 현재 `main`이 아닌 `typescript-coverage-95` 브랜치에 머지되어 있음. `main`으로 promote 시 Worker shell 경로 차이를 먼저 확인할 것(Wiki "Operational Caution" 참조).
