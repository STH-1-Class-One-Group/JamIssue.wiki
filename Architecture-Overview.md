# Architecture Overview

## 백엔드 구조
- `routers/`: API 엔드포인트 진입점
- `services/`: 비즈니스 로직
- `repositories/`: 데이터 접근
- `repository_support*`: 공통 helper
- `config*`: 설정 및 환경 파싱
- `storage*`: 저장소 관련 로직

## 프론트 구조
- 상위 App coordinator가 화면 상태를 조합합니다.
- `useApp*` 계열 hook이 데이터, 액션, 라우팅, 초기화 흐름을 나눠 담당합니다.
- 주요 화면 컴포넌트는 orchestration과 render responsibility를 분리합니다.

## 설계 원칙
- public behavior는 유지
- mixed responsibility는 줄이기
- helper/module 분리 시 불필요한 indirection은 피하기
- 과분할보다 명확한 책임 경계를 우선
