# JamIssue 1.3.0

## 요약

1.3.0은 `STH-1-Class-One-Group/JamIssue`를 **Web Front SPA 전용 레포**로 전환한 릴리즈입니다.

Backend/API, Cloudflare Worker, DB migration, 관리자 페이지, provider-side API contract의 정본은 `ClarusIubar/JamIssue_admin`으로 이동했습니다.

## 기준 정보

- 릴리즈 날짜: 2026-05-20
- 태그: `release-v1.3.0`
- 기준 commit: `466b1221085f944efbc626fcadae905641072ef4`
- 운영 Web Front: [https://daejeon.jamissue.com](https://daejeon.jamissue.com)
- 운영 API: [https://api.daejeon.jamissue.com](https://api.daejeon.jamissue.com)

## 포함된 주요 변경

- backend/provider 구현 제거
- Cloudflare Worker/API 배포 책임 제거
- backend/container/image workflow 제거
- Web Front CI를 frontend-only 기준으로 정리
- production smoke에서 Cloudflare challenge 상황 처리
- CodeQL 분석 대상을 Web Front 기준으로 재검증
- Web Front wiki를 SPA 운영 문서 중심으로 전면 개편

## 책임 경계

이 릴리즈 이후 이 레포는 다음만 소유합니다.

- React SPA source
- Cloudflare Pages 배포
- public client env
- Web Front smoke/test
- API consumer-side compatibility

다음은 `ClarusIubar/JamIssue_admin`이 소유합니다.

- Backend API
- Cloudflare Worker
- Supabase schema/migration
- service-role operation
- 관리자 페이지
- provider-side API contract
- backend deploy workflow

## 검증 evidence

- PR #342: backend/provider 제거  
  https://github.com/STH-1-Class-One-Group/JamIssue/pull/342
- PR #343: Web Actions 재검증 정리  
  https://github.com/STH-1-Class-One-Group/JamIssue/pull/343
- `ci`: success  
  https://github.com/STH-1-Class-One-Group/JamIssue/actions/runs/26153344927
- `production-smoke`: success  
  https://github.com/STH-1-Class-One-Group/JamIssue/actions/runs/26153344933
- `CodeQL - Code Quality: Push on main`: success  
  https://github.com/STH-1-Class-One-Group/JamIssue/actions/runs/26153344173
- `CodeQL - Push on main`: success  
  https://github.com/STH-1-Class-One-Group/JamIssue/actions/runs/26153344200

## 운영 참고

- Web Front runtime API base URL은 `PUBLIC_APP_BASE_URL=https://api.daejeon.jamissue.com`입니다.
- GitHub Actions secrets에는 Web Front public/deploy 값만 유지합니다.
- backend secret, service-role key, Worker runtime secret은 이 레포에 두지 않습니다.
- 모바일 앱 실기기 테스트는 이 릴리즈 범위가 아닙니다.

