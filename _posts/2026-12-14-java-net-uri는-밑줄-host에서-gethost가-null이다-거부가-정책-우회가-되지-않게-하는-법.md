---
title: "java.net.URI는 밑줄 host에서 getHost()가 null이다: 거부가 정책 우회가 되지 않게 하는 법"
date: 2026-12-14 18:00:00 +0900
categories: ["Java", "보안"]
tags: ["java", "uri", "url-검증", "입력검증"]
permalink: /posts/java-net-uri는-밑줄-host에서-gethost가-null이다-거부가-정책-우회가-되지-않게-하는-법/
---

## 브라우저는 열리는데 서버가 거부했다

URL을 받아 접속 가능 여부와 차단 정책을 판정하는 서비스가 있다. 어느 날 host에 밑줄(`_`)이 든 URL이 `invalid url`로 거부되었다. 이런 모양이다.

```
https://my_app.example.com/
```

밑줄은 hostname 표준 문법에 없는 문자다. 그래도 이런 host는 실제로 쓰이고 DNS 조회도 된다. 브라우저도 문제없이 연다.

원인은 URL 검증을 `java.net.URL`에서 `java.net.URI`로 바꾼 데 있었다. `URI`는 이 host를 해석하지 못하고 `getHost()`로 `null`을 돌려준다. 검증 코드는 `null`을 "host 없음"으로 보고 거부했다.

고치다가 반대쪽 위험도 찾았다. 거부를 너무 쉽게 하면 차단 정책 판정이 아예 생략될 수 있었다.

---

## URI가 밑줄 host를 다루는 방식

`java.net.URI`는 authority 부분을 두 가지로 해석한다.

- server-based authority: `[userinfo@]host[:port]` 문법에 맞으면 host, port, userinfo로 나눈다.
- registry-based authority: 문법에 맞지 않으면 나누지 않고 원문만 둔다.

밑줄은 `URI`가 쓰는 hostname 문법(RFC 2396)에 없는 문자다. 그래서 밑줄 host는 registry-based로 떨어진다. 이때 host, port, userinfo가 모두 비고 `getRawAuthority()`에만 원문이 남는다. 예외는 나지 않는다.

JDK 25.0.5에서 직접 실행한 결과다.

{% raw %}
```java
URI u = new URI(s);
System.out.println(u.getHost() + " " + u.getPort() + " " + u.getRawUserInfo() + " " + u.getRawAuthority());
```
{% endraw %}

| 입력 | `getHost()` | `getPort()` | `getRawUserInfo()` | `getRawAuthority()` |
|---|---|---|---|---|
| `https://my_app.example.com:8443/x` | null | -1 | null | `my_app.example.com:8443` |
| `https://my_app.example.com./` | null | -1 | null | `my_app.example.com.` |
| `https://u@my_app.example.com/` | null | -1 | null | `u@my_app.example.com` |
| `https://127.1/` | null | -1 | null | `127.1` |
| `https://a.com./` | `a.com.` | -1 | null | `a.com.` |
| `https://a.com:8443/` | `a.com` | 8443 | null | `a.com:8443` |

host만 사라지는 게 아니다. port도 -1이 된다. `getPort()`를 따로 쓰는 코드는 밑줄 host의 `:8443`을 잃고, origin을 계산하면 port가 빠진다.

userinfo도 같이 사라진다. `u@`가 있어도 `getRawUserInfo()`는 `null`이다. "userinfo가 있으면 거부"를 `getRawUserInfo() != null`로 짰다면 이 경로에서는 검사가 동작하지 않는다.

끝 점은 밑줄 유무에 따라 결과가 갈린다. `a.com.`은 host로 나오지만 `my_app.example.com.`은 `null`이다.

같은 입력을 `URL`로 바꾸면 결과가 다르다.

{% raw %}
```java
URL url = URI.create("https://u@my_app.example.com/").toURL();
url.getHost();      // my_app.example.com
url.getUserInfo();  // u
```
{% endraw %}

`URL` 파서는 밑줄 host를 받는다. userinfo도 조용히 받는다. 그래서 `toURL().getHost()`로 우회하는 방법은 쓰지 않았다. 막아야 할 입력까지 같이 통과하기 때문이다.

---

## 위험 1: null을 모두 거부하면 정상 URL이 막힌다

처음 증상이 이것이다. `getHost() == null`을 무조건 거부하면 밑줄 host를 쓰는 실제 사이트에 접근할 수 없다. 퍼센트 인코딩(`%5F`)이나 `IDN.toASCII`로 바꿔도 해결되지 않는다.

---

## 위험 2: 거부 결과가 "판정 생략"으로 이어진다

수정 중에 코드 리뷰에서 더 위험한 경로를 지적받았다.

URL을 정규화하는 함수가 있었다. host를 얻지 못하면 "무효 URL"을 돌려준다. 그런데 이 결과를 받는 정책 판정 쪽은 무효 URL을 "판정 대상 아님"으로 보고 검사를 건너뛰었다.

첫 수정은 끝 점을 "빈 label"로 보고 거부했다. 그러면 다음 일이 생길 수 있다.

1. 관리자가 `my_app.example.com`을 차단 대상으로 둔다.
2. 사용자가 `my_app.example.com.`(끝 점 하나)으로 접근한다. DNS에서는 같은 서버다.
3. 정규화 함수가 끝 점 때문에 "무효"를 돌려준다.
4. 정책 쪽은 무효 URL이므로 판정을 건너뛴다. 차단되지 않는다.

검증 함수만 보면 거부가 안전해 보인다. 그 결과를 받는 정책 쪽에서는 같은 거부가 "검사하지 않음"으로 바뀌었다. 거부를 추가할 때는 호출한 쪽이 그 결과로 무엇을 하는지까지 봐야 한다. 결국 끝 점 하나는 허용하도록 고쳤다. 정책 쪽 건너뛰기는 코드를 읽고 찾았고, 실제 환경에서 재현하지는 않았다.

---

## 고친 방법: host가 null이고 밑줄이 있을 때만 직접 해석한다

`URI`가 host를 주면 그대로 쓴다. `null`일 때만 raw authority를 직접 해석한다.

{% raw %}
```java
public static Optional<HostAndPort> resolveHostAndPort(URI uri) {
    if (uri.getHost() != null && !uri.getHost().isEmpty()) {
        return Optional.of(new HostAndPort(uri.getHost(), uri.getPort()));
    }
    return parseUnderscoreAuthority(uri.getRawAuthority()); // 규칙에 맞지 않으면 Optional.empty()
}
```
{% endraw %}

host와 port를 쓰는 모든 곳(접속 검증, origin 계산, 정책 URL 정규화)이 이 함수 하나를 거치게 했다. 한 곳이라도 `getHost()`를 직접 부르면 같은 문제가 다시 생긴다.

직접 해석하는 규칙은 좁게 잡았다.

| 규칙 | 이유 |
|---|---|
| `@`가 있으면 거부 | registry-based에서는 `getRawUserInfo()`가 늘 `null`이라 직접 막아야 한다 |
| host에 `_`가 없으면 거부 | `127.1`처럼 밑줄 없이 `null`이 되는 입력은 계속 거부한다. 브라우저는 `127.1`을 `127.0.0.1`로 해석하므로, 받으면 정책이 보는 host와 실제 접속 대상이 달라진다 |
| label은 1~63자, 영문자·숫자·`-`·`_`, `-`로 시작하거나 끝나지 않음, 전체 253자 이하 | 일반 hostname 규칙에 `_`만 더했다 |
| 마지막 label이 숫자뿐이면 거부 | 서비스의 기존 host 검증 규칙과 맞췄다 |
| port는 없거나 1~5자리 숫자이고 65535 이하 | 자릿수를 먼저 봐서 큰 수에서 `NumberFormatException`이 나지 않게 한다 |
| 끝 점은 하나만 허용하고 host에 남긴다 | 위험 2의 수정이다. 점 두 개(`..`)와 점뿐인 host는 거부한다 |

같은 작업에서 빈 label(`a..b`)이나 64자가 넘는 label이 `IDN.toASCII`의 `IllegalArgumentException`으로 500 오류가 나던 것도 400(`invalid url`)으로 바꿨다.

---

## 정리

| 항목 | 내용 |
|---|---|
| 원인 | `java.net.URI`는 밑줄 host를 registry-based authority로 남긴다. host, port, userinfo가 모두 `null` 또는 -1이 된다 |
| 위험 1 | `null`을 무조건 거부하면 정상적인 밑줄 host가 막힌다 |
| 위험 2 | 거부 결과를 받는 쪽이 판정을 건너뛰면 차단 정책이 우회된다 |
| 해결 | host가 `null`이고 밑줄이 있을 때만 raw authority를 좁은 규칙으로 해석한다. 모든 경로가 한 함수를 거치게 한다 |
| 테스트 | 밑줄 host, 끝 점 하나, port 경계(65535, 65536), userinfo, 전각 `＠`, 숫자 마지막 label, 밑줄 없는 `127.1`을 넣는다 |

확인하지 못한 것도 적는다.

- JDK 25 한 버전에서만 실행했다. 다른 버전의 `URI` 동작은 확인하지 않았다.
- 해결 규칙은 단위 테스트로만 고정했다. 실제 서비스 환경에서 재현하지 않았다.
- 정책 판정이 무효 URL을 건너뛰는 경로는 코드를 읽고 찾았다. 실제로 악용되는 것을 본 것은 아니다.
