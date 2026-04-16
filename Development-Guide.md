# Development Guide

## 로컬 개발 흐름
1. 저장소 준비
2. 환경 변수 설정
3. 프론트/백엔드 실행
4. 정적 검증 및 테스트 확인
5. 배포가 필요한 변경이면 `main` 반영 전 smoke 기준까지 확인

## 자주 쓰는 명령
- `npm run lint`
- `npm run typecheck`
- `npm run build`
- `npm run test:all`

## 백엔드 테스트
- `cd backend`
- `python -m pytest tests`

## 개발 시 체크 기준
- 리팩토링은 구조, 책임, 의존성 경계만 바꾸고 동작은 유지합니다.
- 사용자 노출 문구는 기능적으로 필요하지 않으면 바꾸지 않습니다.
- 깨진 UTF-8 문자열은 즉시 복구 대상으로 봅니다.
- PR 단위는 작게 가져가되, 배포 가능한 상태로 닫습니다.

## 개발 원칙
- 기능 수정이 아닌 이상 사용자 노출 문구는 함부로 바꾸지 않습니다.
- UTF-8 깨짐 여부를 함께 확인합니다.
- 리팩토링은 책임 경계를 명확히 하고, 배포 가능한 상태까지 검증합니다.

## 브랜치/PR 원칙
- 기본 브랜치: `main`
- 작업 브랜치 접두사: `codex/`
- 하나의 브랜치에는 하나의 응집된 주제만 담습니다.
- 병합 전에는 최소한 `lint`, `typecheck`, `build`, `test:all`을 확인합니다.

## 코드 구조 개요
### 프론트엔드
- React + TypeScript
- 상위 coordinator hook 기반 상태 조합
- 훅과 컴포넌트의 책임 분리

### 백엔드
- FastAPI
- Router / Service / Repository 계층 구조
- 설정, 저장소, 공통 helper를 분리한 구조

## 주요 문서
- 제품 화면 규칙: `screen-spec.md`
- 제품 구현 현황: `prd-compliance.md`
- 운영 배포 기준: `growgardens-deploy-runbook.md`
- 데이터 수정 절차: `data-operations-runbook.md`
