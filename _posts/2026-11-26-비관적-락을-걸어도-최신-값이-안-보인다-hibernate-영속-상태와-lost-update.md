---
title: "비관적 락을 걸어도 최신 값이 안 보인다: Hibernate 영속 상태와 lost update"
date: 2026-11-26 18:20:00 +0900
categories: ["Java", "JPA"]
tags: ["hibernate", "jpa", "비관적락", "영속성컨텍스트", "동시성"]
permalink: /posts/비관적-락을-걸어도-최신-값이-안-보인다-hibernate-영속-상태와-lost-update/
---

## 락을 걸었는데 옛 값이 나왔다

같은 행을 바꾸는 요청이 동시에 오면 "행을 잠근 뒤 최신 값을 읽고 수정"하는 코드를 쓴다. 코드 리뷰에서 이런 지적을 받았다. **같은 트랜잭션에서 그 행을 먼저 읽었다면, 뒤에 `PESSIMISTIC_WRITE`로 다시 읽어도 최신 값이 아닐 수 있다.**

반신반의해서 H2로 재현했다. 재현됐고, 값이 옛 값에 머무는 데서 끝나지 않았다. 커밋 때 **다른 트랜잭션의 변경을 덮어썼다.**

---

## 실험 환경

- JDK: Corretto 25.0.5
- Hibernate 6.6.53.Final, H2 2.3.232(메모리), 격리 수준 `READ_COMMITTED`
- 엔티티: `License(id, token, owner)`. 초기값은 `token=T0`, `owner=owner0`.
- 동시성은 순차 실행으로 흉내 냈다. 트랜잭션 1이 읽은 뒤, 트랜잭션 2(별도 `EntityManager`)가 `token='T1'`로 바꾸고 커밋한다.

{% raw %}
```java
// tx1
License first = em.find(License.class, 1L);                    // token=T0, 영속 상태
commitTx2();                                                    // tx2: token='T1' 커밋
em.find(License.class, 1L, LockModeType.PESSIMISTIC_WRITE);    // 락 조회
```
{% endraw %}

---

## 결과 1: 락 조회가 옛 값을 돌려준다

| 방법 | 락 조회 SQL | 반환 token | 같은 인스턴스 |
|---|---|---|---|
| 먼저 `find`, 이어서 `find(..., PESSIMISTIC_WRITE)` | `select id from lic where id=? for update` | **T0(옛 값)** | true |
| 먼저 `find`, 이어서 JPQL `setLockMode(PESSIMISTIC_WRITE)` | `select ... from lic ... for update` | **T0(옛 값)** | true |

`em.find`로 락을 건 쪽은 SQL이 `select id`뿐이다. 행은 잠그지만 엔티티 상태를 갱신하지 않는다.

JPQL 쪽이 더 헷갈린다. `for update` 쿼리는 최신 행(`T1`)을 읽었다. 그런데도 이미 영속 상태인 인스턴스가 있으면 **그 인스턴스를 그대로 반환하고 읽은 결과로 덮어쓰지 않는다.** 영속성 컨텍스트는 같은 id에 객체를 하나만 두기 때문이다.

---

## 결과 2: 커밋하면 다른 트랜잭션의 변경을 덮어쓴다

더 큰 문제는 이어서 나온다. 트랜잭션 1이 `token`이 아닌 `owner`만 수정하고 커밋했다.

| 단계 | DB의 token / owner |
|---|---|
| tx2 커밋 직후 | T1 / owner0 |
| tx1 커밋 후(`owner`만 수정) | **T0** / owner-by-tx1 |

커밋 SQL이 이랬다.

{% raw %}
```sql
update lic set owner=?, token=? where id=?
```
{% endraw %}

Hibernate는 기본적으로 **모든 컬럼**을 쓴다. 값은 처음 읽은 스냅샷(`T0`) 기준이다. `owner`만 바꿨는데 `token`이 `T1`에서 `T0`으로 **되돌아갔다.** 트랜잭션 1이 `token`을 직접 `T-by-tx1`로 바꾸면 결과는 `T-by-tx1 / owner0`이 되고 tx2의 변경은 흔적 없이 사라졌다. 전형적인 lost update(갱신 손실)다.

예외도 로그도 없다. 락은 정상으로 얻었고 쿼리도 정상이었다.

---

## 해결

### 1. 락 조회 뒤에 `refresh`한다

{% raw %}
```java
License first = em.find(License.class, 1L);
em.refresh(first, LockModeType.PESSIMISTIC_WRITE);   // 락을 걸며 최신 값으로 다시 채운다
```
{% endraw %}

갱신된 `first.getToken()`이 `T1`이었고(`refresh`는 반환값이 없다), 같은 인스턴스를 유지한 채 커밋 결과도 `T1 / owner-by-tx1`이 됐다.

### 2. 먼저 읽을 때 엔티티를 영속화하지 않는다

락을 걸기 전의 조회를 DTO 투영으로 바꾼다.

{% raw %}
```java
// 엔티티가 아니라 필요한 값만 읽는다. 영속성 컨텍스트에 올라가지 않는다.
Dto dto = em.createQuery(
        "select new Dto(l.id, l.token) from License l where l.id = :id", Dto.class)
        .setParameter("id", 1L)
        .getSingleResult();
```
{% endraw %}

이후 `PESSIMISTIC_WRITE` 조회(`find`, JPQL 모두)에서 `T1`이 최신 값으로 보였고 인스턴스는 새로 로딩됐다(`같은 인스턴스: false`). 커밋 결과도 `T1 / owner-by-tx1`이었다. 엔티티는 락 조회로 처음 읽는 것이 가장 안전하다.

---

## 예상과 다르게 나온 것: @Version

버전 컬럼(`@Version`)이 있는 엔티티는 같은 시나리오에서 조용히 망가지지 않았다.

| 케이스 | 결과 |
|---|---|
| 먼저 `find`, 이어서 `find(..., PESSIMISTIC_WRITE)` | 락 SQL이 `where id=? and version=? for update`. **`OptimisticLockException`** 이 나고 롤백. DB는 tx2의 값(`T1`) 유지 |
| 먼저 `find`, 이어서 `refresh(..., PESSIMISTIC_WRITE)` | token `T1`, version 1로 갱신. 커밋 SQL은 `update ... where id=? and version=?`. DB는 `T1 / owner-by-tx1 / v2` |

`@Version`이 있으면 조용한 손상이 **실패로 바뀐다.** 오류는 나지만 데이터는 지켜진다. 비관적 락만 믿는 코드에서 버전 컬럼이 없다면, 이 문제는 보이지 않은 채 남는다.

---

## 정리

| 항목 | 내용 |
|---|---|
| 현상 | 같은 트랜잭션에서 이미 읽은 엔티티는 `PESSIMISTIC_WRITE` 재조회에서도 옛 상태 그대로 |
| 원인 | 영속성 컨텍스트가 같은 id에 객체 하나만 유지. JPQL이 최신 행을 읽어도 덮어쓰지 않음 |
| 결과 | 커밋 때 전체 컬럼 UPDATE가 옛 스냅샷 값으로 다른 트랜잭션의 변경을 되돌림 |
| 해결 | `em.refresh(entity, PESSIMISTIC_WRITE)` 또는 락 전 조회를 DTO 투영으로 |
| `@Version` | 있으면 `OptimisticLockException`으로 실패(데이터는 보호됨) |

확인하지 못한 것도 적는다. 실제 동시 스레드가 아니라 순차 실행으로 흉내 냈다. H2 2.3.232와 Hibernate 6.6.53 한 조합만 돌렸고 MariaDB 같은 다른 DB에서는 확인하지 않았다. `@DynamicUpdate`, 2차 캐시, `PESSIMISTIC_READ`, 다른 Hibernate 버전은 시험하지 않았다. 다만 "먼저 읽은 엔티티는 락 조회로 갱신되지 않는다"는 규칙은 DB가 아니라 영속성 컨텍스트의 동작이다. 락을 거는 코드를 리뷰할 때 그 앞에서 같은 엔티티를 읽는 곳이 있는지부터 보면 된다.
