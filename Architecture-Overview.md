# Architecture Overview

## 백엔드 구조
- `routers/`: API 엔드포인트 진입점
- `services/`: 비즈니스 로직
- `repositories/`: 데이터 접근
- `repository_support*`: 공통 helper
- `config*`: 설정 및 환경 파싱
- `storage*`: 저장소 관련 로직

### 백엔드 핵심 흐름
- `main.py`는 앱 조립과 라우터 등록에 집중합니다.
- 인증, 마이페이지, 리뷰, 관리자 기능은 router -> service -> repository 흐름을 따릅니다.
- `repository_normalized`는 호환 façade 역할만 남기고, 실제 쿼리는 도메인별 repository로 이동하는 방향을 사용합니다.

## 프론트 구조
- 상위 App coordinator가 화면 상태를 조합합니다.
- `useApp*` 계열 hook이 데이터, 액션, 라우팅, 초기화 흐름을 나눠 담당합니다.
- 주요 화면 컴포넌트는 orchestration과 render responsibility를 분리합니다.

### 프론트 핵심 흐름
- `App.tsx`는 coordinator 반환값을 받아 stage/UI에 전달합니다.
- 상위 hook은 state, loaders, actions, navigation, bootstrap 책임을 분리합니다.
- 최근 리팩토링 기준으로 `route actions`, `tab loaders`, `shell navigation`, `bootstrap`, `view models`는 독립된 보조 helper를 가집니다.

## 데이터/인증 구조
- 내부 계정과 외부 로그인 정체성은 분리합니다.
- `user`는 내부 서비스 계정입니다.
- `user_identity`는 외부 provider 식별자입니다.
- 같은 이메일이라고 해도 자동 병합하지 않습니다.

## 실시간 알림 구조
- 알림 목록은 REST로 읽습니다.
- 실시간 반영은 SSE 스트림을 사용합니다.
- `created`, `read`, `all-read`, `deleted`, `heartbeat` 이벤트를 구분합니다.

## 설계 원칙
- public behavior는 유지
- mixed responsibility는 줄이기
- helper/module 분리 시 불필요한 indirection은 피하기
- 과분할보다 명확한 책임 경계를 우선

## 관련 위키
- [PRD Compliance](PRD-Compliance)
- [Screen Spec](Screen-Spec)
- [Auth and Identity](Auth-and-Identity)
- [Notification SSE Architecture](Notification-SSE-Architecture)
- [Community Routes](Community-Routes)
- [Code Flow Diagrams](Code-Flow-Diagrams)
- [Refactor Roadmap](Refactor-Roadmap)
