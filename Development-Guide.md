# Development Guide

## 로컬 개발 흐름
1. 저장소 준비
2. 환경 변수 설정
3. 프론트/백엔드 실행
4. 정적 검증 및 테스트 확인

## 자주 쓰는 명령
- `npm run lint`
- `npm run typecheck`
- `npm run build`
- `npm run test:all`

## 개발 원칙
- 기능 수정이 아닌 이상 사용자 노출 문구는 함부로 바꾸지 않습니다.
- UTF-8 깨짐 여부를 함께 확인합니다.
- 리팩토링은 책임 경계를 명확히 하고, 배포 가능한 상태까지 검증합니다.

## 코드 구조 개요
### 프론트엔드
- React + TypeScript
- 상위 coordinator hook 기반 상태 조합
- 훅과 컴포넌트의 책임 분리

### 백엔드
- FastAPI
- Router / Service / Repository 계층 구조
- 설정, 저장소, 공통 helper를 분리한 구조
