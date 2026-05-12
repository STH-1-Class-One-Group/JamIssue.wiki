# 릴리즈 노트

JamIssue 릴리즈 노트는 모든 앱 버전을 같은 템플릿으로 관리합니다. 각 버전 상세 페이지에는 사용자 관점 변화, 운영/보안/품질 변화, 포함 PR/커밋, 검증 근거, 제외 범위를 같은 순서로 기록합니다.

## 작성 기준

- 이전 릴리즈와 중복되는 항목은 제외합니다.
- 근거가 부족한 과거 버전도 섹션을 생략하지 않고 `당시 기록 없음`, `확인 필요`, `해당 없음`으로 표시합니다.
- 문서 링크는 GitHub Wiki에서 클릭 가능한 Wiki-safe 링크를 사용합니다.
- 앱 버전은 GitHub Release/tag 발행 후 정식 릴리즈로 관리합니다.

## 버전 목록

| 버전 | 상태 | 릴리즈 날짜 | 태그 | 기준 commit | 상세 문서 |
| --- | --- | --- | --- | --- | --- |
| 1.2.11 | 후보 | 미정 | 미발행 | `bfb636ae83ca2447030669d81e132a5cda4c1047` 이후 진행 중 | [1.2.11](Release-Notes-1.2.11) |
| 1.2.10 | 정식 릴리즈 | 2026-05-12 | `release-v1.2.10` | `3984be45ca5b292c4e0bef7482f87fdf74159e86` | [1.2.10](Release-Notes-1.2.10) |
| 1.2.9 | 정식 릴리즈 | 2026-05-11 | `release-v1.2.9` | `6385c2172d17bb3e22794dd21619409ebef00acd` | [1.2.9](Release-Notes-1.2.9) |
| 1.2.8 | 정식 릴리즈 | 2026-05-10 | `release-v1.2.8` | `ee7bde3f76f0d700ff774e2527b2061ce68d0108` | [1.2.8](Release-Notes-1.2.8) |
| 1.2.7 | 정식 릴리즈 | 2026-05-05 | `release-v1.2.7` | `c6e1db0f36baeb7232c475ba35639a29133a12e9` | [1.2.7](Release-Notes-1.2.7) |
| 1.2.6 | 정식 릴리즈 | 2026-04-29 | `release-v1.2.6` | `4da3cdba9243528d812af45f5198497be9700f5c` | [1.2.6](Release-Notes-1.2.6) |
| 1.2.5 | 정식 릴리즈 | 2026-04-17 | `release-v1.2.5` | `1340a2acad15bacf443c92d0da374b8009c0ee5f` | [1.2.5](Release-Notes-1.2.5) |
| 1.2.4 | 정식 릴리즈 | 2026-04-17 | `release-v1.2.4` | `e986c4d45b017c815b3d6ba795d3cc2bb6ba5f47` | [1.2.4](Release-Notes-1.2.4) |
| 1.2.3 | 정식 릴리즈 | 2026-04-16 | `release-v1.2.3` | `5b88096095748402c5de6438faaab8bcd2984d90` | [1.2.3](Release-Notes-1.2.3) |
| 1.2.2 | 정식 릴리즈 | 2026-04-15 | `release-v1.2.2` | `3c91ed488b17ccea689dd2a699a55c966ff6585b` | [1.2.2](Release-Notes-1.2.2) |
| 1.2.1 | 정식 릴리즈 | 2026-04-15 | `release-v1.2.1` | `b969a14c5878e1984c6cdcea58175b808301aae7` | [1.2.1](Release-Notes-1.2.1) |
| 1.2.0 | 정식 릴리즈 | 2026-04-15 | `release-v1.2.0` | `085f6d7ae0df0ce1fb4740851699cb33cbf672d0` | [1.2.0](Release-Notes-1.2.0) |
| 1.1.5 | 정식 릴리즈 | 2026-04-14 | `release-v1.1.5` | `724d7886aa9cbb0fd2b60b76056d7cfffa95f8e5` | [1.1.5](Release-Notes-1.1.5) |
| 1.1.4 | 정식 릴리즈 | 2026-04-13 | `release-v1.1.4` | `a542c0d5b7f9787ce14b5dd1ec0f2213cc2b9969` | [1.1.4](Release-Notes-1.1.4) |
| 1.1.3 | 정식 릴리즈 | 2026-04-12 | `release-v1.1.3` | `66fd3fd75e5054a6f4f6b02dcf4040794904c304` | [1.1.3](Release-Notes-1.1.3) |
| 1.1.2 | 정식 릴리즈 | 2026-04-12 | `release-v1.1.2` | `f496345109c4695c65f18aca55778eed598f012a` | [1.1.2](Release-Notes-1.1.2) |
| 1.1.0 | 정식 릴리즈 | 2026-04-12 | `release-v1.1` | `78c4759758249a60bd76a83d630d51efbbbf35cc` | [1.1.0](Release-Notes-1.1.0) |
| 1.0.0 | 정식 릴리즈 | 2026-04-05 | `release` | `47070fe0151451adb3beadf0238281ce7111b112` | [1.0.0](Release-Notes-1.0.0) |

## 후보/흡수 기록

| 후보 | 처리 |
| --- | --- |
| 과거 1.2.11 후보 | 정식 발행하지 않음. 기존 architecture/interface-locality regression 후보 범위는 [1.2.10](Release-Notes-1.2.10)에 흡수 |

## 초기 제출/발표 아카이브

아래 태그는 semver 앱 릴리즈가 아니라 제출/발표 아카이브입니다.

| 태그 | 구분 |
| --- | --- |
| `final-submission` | 초기 제출 아카이브 |
| `presentation-version` | 발표 버전 아카이브 |
| `presentation-version-final` | 발표 버전 최종 아카이브 |

## 관련 문서

- [배포 런북](Deploy-Runbook)
- [개발 가이드](Development-Guide)
- [리팩터 로드맵](Refactor-Roadmap)
- [API 호환성 정책](API-Compatibility-Policy)
