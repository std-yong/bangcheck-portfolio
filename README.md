# bangcheck (portfolio)

**BangCheck 백엔드에서 본인이 담당한 체크리스트 도메인의 코드·회고를 정리한 레포.**

- **원본 레포**: [SWYP-Backend/BangCheck](https://github.com/SWYP-Backend/BangCheck) (Organization, 팀 5인)
- **기간**: 2026.04 ~ 2026.05 (약 1개월 집중)
- **본인 역할**: 체크리스트 도메인 BE 전담 + CI/CD 파이프라인 + 운영 보안 fix
- **본인 작업량 (원본 기준)**: commit 30 / PR 20 (merged 14)

---

## 한 줄 요약

처음 자취하는 사용자를 위한 매물 체크리스트 서비스에서, **단일 enum 컬럼으로 분류하던 항목 구조를 한 사용자가 여러 성향을 동시에 가질 수 있는 3계층 + 연결 테이블 구조로 재설계**했습니다. 운영 중 발생한 **Hibernate ActionQueue flush 순서로 인한 409 Conflict**를 추적해 해결했고, **API 책임을 작성용/설정용으로 분리해 서버를 source of truth로 두는** 구조를 만들었습니다.

---

## 디렉토리

```
.
├── src/
│   ├── checklist/                          # 본인 담당 도메인
│   │   ├── controller/ChecklistController.java
│   │   ├── service/ChecklistService.java
│   │   ├── dto/{request,response}/
│   │   ├── entity/                         # ChecklistItem, ChecklistOption, UserTypeSelection, UserChecklistSetting, ...
│   │   └── repository/
│   └── global/exception/ChecklistErrorCode.java
├── migrations/                             # 본인 작성 Flyway 마이그레이션
│   ├── V6__create_checklist_tables.sql     # (컨텍스트용, 본인 작성 아님)
│   ├── V8__add_owner_user_id_to_checklist_items.sql
│   ├── V9__create_user_type_selections_table.sql
│   ├── V10__create_user_checklist_settings_table.sql
│   ├── V19__reseed_checklist_data.sql      # 운영 시드 정합성 복구
│   ├── V20__correct_checklist_seed_data.sql
│   ├── V22__realign_checklist_item_type_mapping.sql
│   ├── V23__drop_checklist_item_user_type_column.sql
│   └── V24__fix_checklist_item_type_classification.sql
├── tests/ChecklistServiceTest.java         # Mockito 12 케이스
├── ci-cd/
│   ├── deploy-backend.yml                  # GitHub Actions
│   └── ec2-setup.sh
├── docs/
│   ├── architecture.md                     # 도메인 구조 / API / 핵심 결정
│   └── incidents/                          # 4건의 회고
│       ├── 01-checklist-3tier-redesign.md
│       ├── 02-api-split-source-of-truth.md
│       ├── 03-actionqueue-flush-409.md
│       └── 04-prod-500-validation.md
└── AUTHORS.md
```

---

## 주요 결정 (요약)

| 결정 | 이유 | 자세히 |
|---|---|---|
| 항목 분류를 단일 enum → 3계층(`DEFAULT`/`USER_TYPE`/`CUSTOM`) + 연결 테이블 | 한 사용자가 여러 유형 동시 보유 가능해야 함 | [incidents/01](docs/incidents/01-checklist-3tier-redesign.md) |
| `/items`(작성용) / `/items/all`(설정용) 분리 | 같은 엔티티라도 화면 목적 다르면 API 책임 분리 / 서버가 source of truth | [incidents/02](docs/incidents/02-api-split-source-of-truth.md) |
| `saveSettings`에서 `deleteByUserId` 직후 `flush()` 명시 호출 | Hibernate ActionQueue가 INSERT를 DELETE보다 먼저 flush해 UNIQUE 충돌 | [incidents/03](docs/incidents/03-actionqueue-flush-409.md) |
| 에러 응답을 `ErrorCode` enum + `code` 필드로 표준화 | FE가 HTTP 상태 대신 도메인 코드로 분기 가능 | [incidents/04](docs/incidents/04-prod-500-validation.md) |

---

## 이 프로젝트가 보여 주는 것

- **JPA 동작 원리** — Hibernate Write-Behind와 ActionQueue 실행 순서를 직접 추적해본 경험. "ORM이 알아서"가 깨지는 경계를 손으로 확인.
- **도메인 모델링** — "지금 데이터"가 아니라 "예외 케이스에서 깨지지 않는 구조"로 설계하는 사고. 단일 enum → 연결 테이블 전환.
- **API 책임 분리** — 같은 엔티티라도 소비자(화면)가 다르면 책임을 나눠야 한다. source of truth가 어디 있어야 하는지 명확히 결정한 경험.
- **표준 에러 응답 + 코드 분기** — FE 협업에서 합의를 코드로 굳히는 사고. 프론트가 메시지 텍스트 의존 없이 enum 코드로 분기 가능.
- **운영 hotfix 흐름** — systemd 로그 → 스택 → 요청 페이로드로 좁혀 들어가는 추적 방식.
- **장애 원인 규명 방식**: 409는 재현 조건(같은 사용자가 설정을 두 번째 저장할 때부터 발생)을 특정한 뒤 코드 순서와 실제 SQL 실행 순서를 비교해 원인을 찾았고, 단기 처방(`flush()`)과 근본 개선(diff 기반 업데이트)을 나눠 기록했다. ([incidents/03](docs/incidents/03-actionqueue-flush-409.md))

---

## 한계와 다음 개선

- **diff 기반 업데이트 미구현** — `saveSettings`의 `flush()` 호출은 단기 처방. 근본적으로는 변경분만 추가/삭제하는 diff 기반 업데이트가 더 안전. 개선안은 PR(#179)에 함께 남김.
- **운영 수치 부재** — 주간 요청 수 / p95 / 에러율 같은 운영 메트릭은 현재 측정값이 없음. APM/모니터링 단계는 다음 학습 주제.
- **다른 도메인 코드 미포함** — 본 정리 레포는 본인 담당 영역만 발췌. 다른 도메인(사용자/매물/맵) 컨텍스트는 원본 SWYP-Backend/BangCheck 참고.

---

## 근거 PR (원본 레포)

| PR | 내용 |
|---|---|
| [#76](https://github.com/SWYP-Backend/BangCheck/pull/76) | 사용자 맞춤 체크리스트 API 구현 |
| [#120](https://github.com/SWYP-Backend/BangCheck/pull/120) | 첫 자취형(FIRST_TIMER) 유저 타입 추가 |
| [#131](https://github.com/SWYP-Backend/BangCheck/pull/131) | 체크리스트 설정 벌크 저장 API |
| [#140](https://github.com/SWYP-Backend/BangCheck/pull/140) | GitHub Actions + EC2 systemd CI/CD |
| [#168](https://github.com/SWYP-Backend/BangCheck/pull/168) | 시드 데이터 V19 재정의 (중복 INSERT 누적 정리) |
| [#177](https://github.com/SWYP-Backend/BangCheck/pull/177) | 설정 페이지 전용 항목 조회 API |
| [#179](https://github.com/SWYP-Backend/BangCheck/pull/179) | saveSettings 409 — flush 명시 호출 |
| [#184](https://github.com/SWYP-Backend/BangCheck/pull/184) | CUSTOM 항목 추가 시 409 해결 |
| [#185](https://github.com/SWYP-Backend/BangCheck/pull/185) | 항목 정렬 흔들림 (displayOrder NULLS LAST) |
| [#186](https://github.com/SWYP-Backend/BangCheck/pull/186) | 선택한 유저 타입 조회 API |
| [#191](https://github.com/SWYP-Backend/BangCheck/pull/191) | 항목 분류·성향 매핑 구조 정리 V22 |
| [#209](https://github.com/SWYP-Backend/BangCheck/pull/209) | CUSTOM 항목 추가 시 409 후속 정리 |
| [#211](https://github.com/SWYP-Backend/BangCheck/pull/211) | DEFAULT/USER_TYPE 분류 정정 |

원본 GitHub에서 author `std-yong`로 필터하면 모든 커밋·PR 확인 가능.
