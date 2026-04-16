# PRD Compliance

JamIssue가 현재 PRD 대비 어느 정도까지 구현되었는지, 그리고 어떤 영역이 아직 후속 과제로 남아 있는지 정리한 페이지입니다.

## 전체 상태 맵

```mermaid
flowchart LR
    A["구현됨"] --> A1["탭 구조 / 지도 / 스탬프 / 후기 / 코스 / 마이 / 인증"]
    B["부분 구현"] --> B1["UX 완성도 / 데이터 운영 정교화 / 복귀 상태"]
    C["후속 과제"] --> C1["관리자 확장 / 관측성 / 일부 운영 도구"]
```

## 구현됨

### 1. 네비게이션 및 레이아웃

- 하단 탭 `지도 / 피드 / 코스 / 마이`
- 지도 탭 중심 구조
- 탭별 분리된 화면 구성
- 드로워 기반 `closed / partial / full` 상태

### 2. 스탬프와 방문 기록

- `user_stamp` 기반 방문 기록
- 같은 장소도 날짜가 다르면 다시 적립 가능
- `visit_ordinal` 기반 `n번째 방문` 표시
- 방문 기록과 travel session 집계

### 3. 방문 인증 후기 제한

- 후기 작성은 `stamp_id` 기반
- 방문 기록 없는 후기 작성 불가
- API 차원에서도 `stamp_id` 정합성 강제

### 4. 24시간 코스 묶음

- `travel_session` 기반 경로 묶음
- 24시간 이내 방문 기록 집계
- `popular / latest` 코스 정렬 제공

### 5. 댓글과 좋아요

- 댓글, 대댓글, 좋아요 기능
- 댓글 시트와 특정 댓글 하이라이트 이동

### 6. 마이페이지

- 프로필, 방문, 후기, 코스, 관리자 정보 집계
- 방문 고유 장소 수 / 누적 스탬프 수 통계
- 게스트 / 사용자 / 관리자 상태 분리

### 7. 인증

- 네이버 로그인
- 카카오 로그인
- provider 기반 `user_identity` 구조

### 8. 축제 정보 레이어

- 축제 목록
- 배너 이벤트
- 지도와 분리된 정보성 드로워

## 구현됨 상태 다이어그램

```mermaid
mindmap
  root((Implemented))
    Navigation
      지도
      피드
      코스
      마이
    Visit & Stamp
      user_stamp
      visit_ordinal
      travel_session
    Review
      stamp-gated write
      comments
      likes
    My Page
      profile
      stats
      routes
      admin summary
    Auth
      naver
      kakao
      user_identity
```

## 부분 구현

### 1. 지도 탭 UX 완성도

- 주요 기능은 동작하지만, 화면 밀도와 상호작용 완성도는 계속 개선 중

### 2. 이전 상태 복귀

- 기본 복귀 흐름은 구현됐지만, 일부 세부 UX는 후속 개선 여지 있음

### 3. 장소 이미지 운영 데이터

- 운영 경로와 데이터 구조는 있으나, 데이터 정리와 운영 입력 상태는 계속 보강 중

## 후속 과제

### 1. 관리자 기능 확장

- 관리자 기능은 일부만 구현되어 있고, 운영 확장 여지가 남아 있음

### 2. 관측성

- 운영 관측성, 모니터링, 장애 추적은 계속 후속 과제로 남아 있음

### 3. 운영 도구

- 대량 정리, 세밀한 운영 moderation, 운영자 편의 기능은 후속 대상

## API 표면

현재 운영 경로에서 확인되는 핵심 API 축은 아래와 같습니다.

- `GET /api/health`
- `GET /api/auth/providers`
- `GET /api/auth/me`
- `POST /api/auth/logout`
- `PATCH /api/auth/profile`
- `GET /api/auth/naver/login`
- `GET /api/auth/naver/callback`
- `GET /api/auth/kakao/login`
- `GET /api/auth/kakao/callback`
- `GET /api/bootstrap`
- `GET /api/map-bootstrap`
- `GET /api/reviews`
- `POST /api/reviews/upload`
- `POST /api/reviews`
- `GET /api/reviews/:reviewId/comments`
- `POST /api/reviews/:reviewId/comments`
- `POST /api/reviews/:reviewId/like`
- `POST /api/stamps/toggle`
- `GET /api/courses/curated`
- `GET /api/community-routes`
- `POST /api/community-routes`
- `POST /api/community-routes/:routeId/like`
- `GET /api/my/routes`
- `GET /api/my/summary`
- `GET /api/banner/events`
- `GET /api/festivals`

## 검증 기준

- `backend`
- `frontend`
- `deploy-pages`
- `deploy-worker`
- `smoke`
- `protected-smoke`
- `Analyze (python)`
- `Analyze (javascript-typescript)`

## 관련 문서

- [Screen Spec](Screen-Spec)
- [Community Routes](Community-Routes)
- [Auth and Identity](Auth-and-Identity)
- [Deploy Runbook](Deploy-Runbook)
