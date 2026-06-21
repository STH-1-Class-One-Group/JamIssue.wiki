# Release Notes

JamIssue Web Front service 릴리즈 기록입니다.

1.3.0부터는 MSA 전환 과정의 Web Front service 릴리즈로 관리합니다. Web Front는 화면, UX, consumer contract, E2E/QA를 소유합니다. Backend/API, Worker, DB, 관리자 서비스의 provider contract와 운영 API는 별도 소유권에서 관리합니다.

## 버전 목록

| 버전 | 상태 | 릴리즈 날짜 | 태그 | 기준 commit | 상세 문서 |
| --- | --- | --- | --- | --- | --- |
| 1.3.7 | 후보 | 미발행 | 미발행 | TBD | [1.3.7](Release-Notes-1.3.7) |
| 1.3.6 | 후보 | 미발행 | 미발행 | TBD | [1.3.6](Release-Notes-1.3.6) |
| 1.3.5 | 후보 | 미발행 | 미발행 | TBD | [1.3.5](Release-Notes-1.3.5) |
| 1.3.3 | 후보 | 미발행 | 미발행 | TBD | [1.3.3](Release-Notes-1.3.3) |
| 1.3.2 | 정식 릴리즈 | 2026-06-12 | `release-v1.3.2` | `e6fd3517e5ea1a8f98ba2793037b092d0efc086b` | [1.3.2](Release-Notes-1.3.2) |
| 1.3.1 | 정식 릴리즈 | 2026-05-30 | `release-v1.3.1` | `be513bc475ba9e7470a8b945e8e9032e18c36cbe` | [1.3.1](Release-Notes-1.3.1) |
| 1.3.0 | 정식 릴리즈 | 2026-05-20 | `release-v1.3.0` | `466b1221085f944efbc626fcadae905641072ef4` | [1.3.0](Release-Notes-1.3.0) |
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
| 1.1.5 | 정식 릴리즈 | 당시 기록 없음 | 확인 필요 | 확인 필요 | [1.1.5](Release-Notes-1.1.5) |
| 1.1.4 | 정식 릴리즈 | 당시 기록 없음 | 확인 필요 | 확인 필요 | [1.1.4](Release-Notes-1.1.4) |
| 1.1.3 | 정식 릴리즈 | 당시 기록 없음 | 확인 필요 | 확인 필요 | [1.1.3](Release-Notes-1.1.3) |
| 1.1.2 | 정식 릴리즈 | 당시 기록 없음 | 확인 필요 | 확인 필요 | [1.1.2](Release-Notes-1.1.2) |
| 1.1.0 | 정식 릴리즈 | 당시 기록 없음 | 확인 필요 | 확인 필요 | [1.1.0](Release-Notes-1.1.0) |
| 1.0.0 | 정식 릴리즈 | 당시 기록 없음 | 확인 필요 | 확인 필요 | [1.0.0](Release-Notes-1.0.0) |

## 릴리즈 기준

Web Front service 릴리즈는 다음을 만족해야 합니다.

- Web Front PR merge 또는 docs-only `[skip ci]` main 반영
- 코드 변경 시 CI 통과
- 코드 변경 시 production-smoke 통과
- 코드 변경 시 CodeQL 통과
- 필요한 경우 Wiki Release Notes 갱신
- GitHub Release 발행

## 관련 문서

- [MSA Service Ownership](MSA-Service-Ownership)
- [Deploy Runbook](Deploy-Runbook)
- [Architecture Overview](Architecture-Overview)
- [API Compatibility Policy](API-Compatibility-Policy)
