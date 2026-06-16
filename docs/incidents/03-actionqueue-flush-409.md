# 사건 #3 — Hibernate ActionQueue로 본 409 Conflict

## 문제

같은 사용자가 체크리스트 설정을 **두 번째 저장하면 `409 Conflict`**가 발생했다. 첫 저장은 성공, 두 번째부터 UNIQUE 제약 위반.

`UserChecklistSetting`은 `(user_id, item_id)` 복합 UNIQUE 제약이 걸려있고, `saveSettings`는 기존 설정을 모두 지운 뒤 새로 INSERT하는 방식이었다.

## 원인 추적

Hibernate에는 **쓰기 지연(Write-Behind)** 이 있어서, 영속성 컨텍스트는 SQL을 바로 실행하지 않고 ActionQueue에 쌓아뒀다가 flush 시점에 일괄 반영한다. 문제는 **ActionQueue의 실행 순서가 작성 코드 순서와 무관**하다는 점.

```
[코드 순서]   delete → insert
[실제 SQL]   INSERT(❌ UNIQUE 위반) → DELETE
```

ActionQueue는 INSERT를 DELETE보다 먼저 실행하도록 정렬한다. 기존 `(user_id, item_id)`가 살아있는 상태에서 같은 값으로 INSERT를 먼저 시도하니 UNIQUE에 부딪힘.

## 왜 update가 아닌 delete-insert를 택했나

저장 요청마다 사용자가 활성화/비활성화하는 항목 수가 다르다. 변경분만 UPDATE하려면 항목별 diff 처리가 필요한데, 초기 구현 단순화를 위해 **전체 삭제 후 재삽입** 방식을 선택했다. 구현은 단순하지만 flush 순서와 UNIQUE가 충돌한 것.

## 해결 (단기)

`deleteByUserId` 직후 `flush()`를 명시적으로 호출해 DELETE SQL이 INSERT 전에 DB에 반영되도록 순서를 강제.

```java
public void saveSettings(Long userId, List<Long> disabledItemIds) {
    userChecklistSettingRepository.deleteByUserId(userId);
    userChecklistSettingRepository.flush();   // ← 핵심 한 줄

    List<UserChecklistSetting> settings = disabledItemIds.stream()
        .map(id -> UserChecklistSetting.disabled(userId, id))
        .toList();
    userChecklistSettingRepository.saveAll(settings);
}
```

## 다른 접근 (검토만)

- `@Modifying + @Query`로 JPQL DELETE를 직접 실행 → 쓰기 지연 우회
- `deleteAllInBatch()` → 같은 이유로 순서 문제 회피
- diff 기반 업데이트 → 가장 정석이지만 복잡도 증가

당시 코드 베이스가 이미 `deleteByUserId` 패턴을 쓰고 있어서, **변경 범위를 최소화하는 `flush()` 단기 처방**을 택했다.

## 한계와 다음 개선 (장기)

`flush()`는 임시 처방이다. 근본적으로는 **변경분만 추가/삭제하는 diff 기반 업데이트**가 더 안전하다고 판단해 개선안을 PR에 남겼다.

## 배운 점

쓰기 지연을 알고 있어도, ActionQueue의 **실행 순서 규칙**까지는 예상하지 못했다. "ORM이 알아서 처리한다"는 가정을 버리고, flush 타이밍과 DB 제약 조건이 어떻게 충돌하는지 직접 확인해야 한다.

## 근거 PR

- #179 — saveSettings 409 — deleteByUserId 직후 flush 호출
- #184 — CUSTOM 항목 추가 시 409 에러 해결 (같은 패턴)
- #209 — CUSTOM 항목 추가 409 후속 정리
