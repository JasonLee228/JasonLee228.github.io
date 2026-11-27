---
title: "Jackson 3에서 Long 필드가 1.9를 조용히 1로 자른다: ACCEPT_FLOAT_AS_INT 기본값과 거부하는 방법"
date: 2026-11-26 18:00:00 +0900
categories: ["Java", "Spring"]
tags: ["jackson", "jackson-3", "역직렬화", "입력검증", "spring-boot"]
permalink: /posts/jackson-3에서-long-필드가-소수-입력을-조용히-자른다-accept_float_as_int-기본값과-거부하는-방법/
---

## 서비스 검증을 통과한 값이 요청과 달랐다

수량을 받는 API가 있다. 요청 DTO는 `Long quantity`이고, 서비스는 "1 이상 100 이하"만 검사한다. 사용자가 `{"quantity": 1.9}`를 보내면 어떻게 될까.

예외가 나지 않는다. 서비스에는 `1`이 들어온다. 검사는 통과하고, 사용자가 보낸 값과 다른 수량이 처리된다. 소수부가 **검사 이전에** 사라졌기 때문에 서비스 코드는 원래 값을 볼 방법이 없다.

코드 리뷰에서 이 경로를 지적받았다. 직접 돌려 확인했다.

---

## 실험 환경

- JDK: Corretto 25.0.5
- Jackson 3: `tools.jackson.core:jackson-databind:3.1.7` (`jackson-annotations`는 Jackson 3도 2.x 패키지를 쓴다)
- 비교용 Jackson 2: databind 2.19.4
- 단일 파일을 `java -cp ... Main.java`로 실행했다.

{% raw %}
```java
record Req(Long quantity) {}
class Body { public Long quantity; }

JsonMapper mapper = JsonMapper.builder().build();
mapper.isEnabled(DeserializationFeature.ACCEPT_FLOAT_AS_INT);   // true
mapper.readValue("{\"quantity\":1.9}", Req.class);
```
{% endraw %}

---

## 기본 mapper의 결과

`record`와 `public Long` 필드 결과는 같았다. `long`, `Long`, `int`, `Integer` 네 타입 모두 같은 결과였다.

| 입력 | 결과 |
|---|---|
| `{"quantity":1.9}` | 예외 없음, 값 **1** |
| `{"quantity":2.0}` | 예외 없음, 값 2 |
| `{"quantity":1e2}` | 예외 없음, 값 100 |
| `{"quantity":3}` | 값 3 |
| `{"quantity":"1.9"}` | `InvalidFormatException: Cannot deserialize value of type java.lang.Long from String "1.9"` |

**숫자 소수는 자르고, 문자열 소수는 거부한다.** 원인은 `DeserializationFeature.ACCEPT_FLOAT_AS_INT`다. 기본값이 `true`다. 같은 입력을 Jackson 2.19.4로 돌려도 결과가 같았다. 그래서 이 동작은 Jackson 3으로 올라서 생긴 변화가 아니다. 다만 Jackson 3 전환 때 DTO를 다시 살펴보는 김에 확인해 볼 만하다.

---

## 거부하는 방법 네 가지

| 방법 | 1.9 | 2.0 | 1e2 |
|---|---|---|---|
| 전역 `disable(ACCEPT_FLOAT_AS_INT)` | 거부 | 거부 | 거부 |
| `@JsonFormat(lenient = OptBoolean.FALSE)` | **통과(1)** | 통과 | 통과 |
| `withConfigOverride(Long.class, ... forLeniency(false))` | **통과(1)** | 통과 | 통과 |
| `withCoercionConfig(LogicalType.Integer, Float → Fail)` | 거부 | 거부 | 거부 |

`lenient = false`로 막을 수 있을 것 같지만 **막지 못한다.** annotation도, `configOverride`도 컴파일되고 실행되지만 효과가 없다. record와 class 모두, Jackson 2.19.4와 3.1.7 모두 같았다. 소수가 그대로 잘렸다.

동작한 방법은 두 가지다.

{% raw %}
```java
// 1) 전역: 모든 정수 필드에서 소수 입력을 거부한다
JsonMapper.builder()
        .disable(DeserializationFeature.ACCEPT_FLOAT_AS_INT)
        .build();

// 2) 타입 단위: 정수 계열 논리 타입에서 Float 입력만 실패시킨다
JsonMapper.builder()
        .withCoercionConfig(LogicalType.Integer,
                c -> c.setCoercion(CoercionInputShape.Float, CoercionAction.Fail))
        .build();
```
{% endraw %}

거부될 때 메시지는 다음과 같다.

{% raw %}
```text
InvalidFormatException: Cannot coerce Floating-point value (1.9) to `java.lang.Long` value (but could if coercion was enabled using `CoercionConfig`)
```
{% endraw %}

주의할 점이 있다. 두 방법 모두 **`2.0`과 `1e2`도 거부한다.** 정수값이어도 소수점 표기나 지수 표기로 오면 막힌다. 이 입력을 허용해야 하는 클라이언트가 있으면 먼저 확인해야 한다.

`Short`, `BigInteger`는 이번에 돌려 보지 않았다. `CoercionConfig`는 `LogicalType.Integer` 단위라서 정수 계열 전체에 적용될 것으로 보지만, 이 방식으로 거부를 확인한 타입은 `Long`, `long`, `int`뿐이다. 기본 mapper 동작(위 표)은 `Integer`까지 네 타입을 모두 돌렸다.

---

## DTO에서 직접 받는 방법

mapper 설정을 건드리기 어렵다면 요청 DTO만 `BigDecimal`로 받고 정수 여부를 검사한다. 파싱은 전부 성공하므로(`1.9`, `2.0`, `1e2`, 문자열 `"1.9"`까지. `1e2`는 `BigDecimal`에서 `1E+2`로 표기된다) **검사를 직접 해야 한다.**

{% raw %}
```java
record Req(BigDecimal quantity) {
    Req {
        if (quantity != null && quantity.stripTrailingZeros().scale() > 0) {
            throw new IllegalArgumentException("quantity는 정수여야 한다");
        }
    }
}
```
{% endraw %}

위 판정식은 실험에서 `1.9`와 `"1.9"`를 비정수로, `2.0`, `1e2`, `3`을 정수로 판정했다. 다만 이 식을 검증된 권장안으로 내놓는 것은 아니다. 범위나 `null`, 매우 큰 지수는 따로 봐야 한다.

---

## 어떻게 고를까

| 상황 | 선택 |
|---|---|
| 모든 API가 정수 필드에서 소수를 거부해야 한다 | 전역 `disable`. 공용 mapper를 쓰는 다른 코드가 소수를 기대하는지 먼저 본다 |
| 정수 계열만 막고 다른 기본값은 건드리고 싶지 않다 | `CoercionConfig` |
| 특정 요청 DTO 하나만 막는다 | `BigDecimal` + 생성자 검사 |

공용 mapper를 바꾸면 영향 범위가 크다. 다른 서비스가 같은 mapper로 외부 응답을 읽고 있다면, 그쪽에서 `2.0` 같은 값이 갑자기 거부될 수 있다. 그래서 우리는 요청 DTO 범위에서 거부하는 쪽을 택했다.

---

## 정리

| 항목 | 내용 |
|---|---|
| 현상 | 정수 필드에 `1.9`가 오면 예외 없이 `1`로 잘림 |
| 원인 | `ACCEPT_FLOAT_AS_INT` 기본값 `true` (Jackson 2.19.4, 3.1.7 동일) |
| 문자열 `"1.9"` | 거부됨. 숫자만 잘림 |
| 동작하지 않는 것 | `@JsonFormat(lenient = FALSE)`, `configOverride`의 lenient |
| 동작하는 것 | 전역 `disable`, `CoercionConfig`, `BigDecimal` 직접 검사 |
| 부작용 | 전역·`CoercionConfig` 방식은 `2.0`, `1e2`도 거부 |

한 머신에서 위 버전 두 가지만 확인한 결과다. 단위 테스트에 `1.9` 입력이 거부되는지 한 줄 넣어 두면, 이후 mapper 설정이 바뀌어도 알아챌 수 있다.
