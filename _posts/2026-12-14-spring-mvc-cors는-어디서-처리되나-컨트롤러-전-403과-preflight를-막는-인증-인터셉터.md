---
title: "Spring MVC CORS는 어디서 처리되나: 컨트롤러 전 403과 preflight를 막는 인증 인터셉터"
date: 2026-12-14 18:20:00 +0900
categories: ["Spring", "웹"]
tags: ["spring", "spring-mvc", "cors", "preflight", "handlerinterceptor"]
permalink: /posts/spring-mvc-cors는-어디서-처리되나-컨트롤러-전-403과-preflight를-막는-인증-인터셉터/
---

## 두 번 겪은 CORS 문제

`WebMvcConfigurer.addCorsMappings`로 CORS를 설정한 Spring MVC 서비스에서 서로 반대 방향의 문제를 두 번 만났다.

1. 컨트롤러 안에 `Origin` 검사와 서비스 고유 오류 응답을 만들어 두었다. 허용 목록 밖 Origin의 요청은 그 코드에 닿지도 않고 `403 Invalid CORS request`로 끝났다.
2. Servlet `CorsFilter`를 `addCorsMappings`로 바꾸자, 허용 목록에 있는 로컬 프런트에서만 CORS 오류가 났다. preflight 요청이 인증 인터셉터에 막혔다.

둘 다 "CORS 처리가 요청 처리 순서의 어디에 있는가"의 문제다. Spring Framework 7.0.10과 6.2.18 소스를 읽고 정리했다. 두 버전의 해당 코드는 같았다.

---

## CORS 처리는 핸들러 체인 맨 앞의 인터셉터다

`DispatcherServlet`이 요청에 맞는 핸들러를 찾을 때 `AbstractHandlerMapping#getHandler`가 실행 체인을 만든다. 요청에 CORS 설정이 있거나 preflight 요청이면 체인에 CORS 처리를 끼워 넣는다.

{% raw %}
```java
// org/springframework/web/servlet/handler/AbstractHandlerMapping.java (7.0.10)
protected HandlerExecutionChain getCorsHandlerExecutionChain(
        HttpServletRequest request, HandlerExecutionChain chain, @Nullable CorsConfiguration config) {

    if (CorsUtils.isPreFlightRequest(request)) {
        PreFlightHttpRequestHandler handler = new PreFlightHttpRequestHandler(config);
        chain.addInterceptor(0, handler);
        return new HandlerExecutionChain(handler, chain.getInterceptors());
    }
    else {
        chain.addInterceptor(0, new CorsInterceptor(config));
        return chain;
    }
}
```
{% endraw %}

일반 요청이면 `CorsInterceptor`를 인터셉터 목록의 0번에 넣는다. 등록한 다른 인터셉터보다 먼저 돈다.

preflight 요청이면 핸들러를 `PreFlightHttpRequestHandler`로 바꾼다. 이 클래스는 `CorsInterceptor`를 상속하고, 같은 객체가 0번 인터셉터로도 들어간다. 컨트롤러 메서드는 호출되지 않는다. 등록한 인터셉터 목록은 그대로 뒤에 붙는다.

두 경우 모두 0번 인터셉터의 `preHandle`이 CORS 판정을 한다.

{% raw %}
```java
// CorsInterceptor#preHandle → invokeCorsProcessor
return corsProcessor.processRequest(this.config, request, response);
```
{% endraw %}

`DefaultCorsProcessor#processRequest`의 결과가 곧 `preHandle`의 반환값이다.

- 거절하면 `rejectRequest`가 상태 403과 본문 `Invalid CORS request`를 쓰고 `false`를 돌려준다. 체인은 여기서 멈춘다.
- 허용하면 CORS 응답 헤더를 쓰고 `true`를 돌려준다. 체인은 다음 인터셉터로 이어진다.

---

## 문제 1: 허용하지 않은 Origin은 컨트롤러 전에 403이다

거절되면 0번에서 체인이 멈춘다. 그래서 뒤에 있는 것은 모두 실행되지 않는다.

- 등록한 인터셉터
- 컨트롤러 안의 `Origin` 검사
- 도메인 예외를 오류 응답으로 바꾸는 `@ControllerAdvice`
- 컨트롤러에서 붙이던 `Cache-Control: no-store` 같은 헤더

응답은 평문 `Invalid CORS request`이고 서비스 고유 오류 코드가 없다. 같은 허용 목록으로 컨트롤러에서도 `Origin`을 검사하고 있었다면, 그 검사는 교차 Origin 거절에는 쓰이지 않는다. `Origin`이 없는 요청이나 same-origin 요청에만 쓰인다.

보안 결과는 같다. 요청은 거절되고 컨트롤러는 실행되지 않는다. 다른 것은 응답 형식뿐이다. 프런트가 오류 코드로 분기한다면 이 응답도 처리해야 한다.

거절이 일어나지 않는 경우도 알아 둔다.

- 요청 경로에 맞는 CORS 설정이 없으면(`config == null`) 바로 `true`다.
- `Origin` 헤더가 없으면 CORS 요청이 아니라서 통과한다. `curl`이나 서버 간 호출은 이 검사를 받지 않는다. 이 방어는 브라우저 요청에만 의미가 있다.
- 응답에 이미 `Access-Control-Allow-Origin`이 있으면 처리를 건너뛴다.
- CORS 매핑은 등록 순서대로 처음 맞는 패턴을 쓴다. 좁은 경로를 `/**`보다 먼저 등록해야 한다.

---

## 문제 2: 허용한 preflight는 인증 인터셉터까지 간다

이번에는 반대다. 허용 목록에 있는 로컬 프런트(`http://localhost:3000`)에서 개발 서버를 부르자 CORS 오류가 났다.

기존에는 Servlet `CorsFilter`가 CORS를 처리했다. 필터는 `OPTIONS` preflight에 바로 응답하고 끝낸다. `DispatcherServlet`과 인터셉터에 닿지 않는다. 이 필터를 지우고 `addCorsMappings`로 옮기자 문제가 드러났다.

1. 브라우저가 preflight `OPTIONS`를 보낸다. 브라우저가 자동으로 보내는 요청이라 `Authorization` 헤더가 없다.
2. 0번 `PreFlightHttpRequestHandler`가 허용 판정을 하고 CORS 헤더를 쓴 뒤 `true`를 돌려준다.
3. 다음 인터셉터인 인증 인터셉터가 실행된다. 토큰이 없으므로 예외를 던진다.
4. 브라우저는 preflight 실패로 보고 실제 요청을 보내지 않는다.

배포 환경은 프런트와 API가 같은 origin이라 preflight가 생기지 않았다. 그래서 로컬 교차 Origin 개발에서만 문제가 보였다.

고친 방법은 인증 인터셉터 맨 앞에서 preflight를 통과시키는 것이다. 처음에는 `OPTIONS` 메서드 전체를 통과시켰다.

{% raw %}
```java
if (HttpMethod.OPTIONS.matches(request.getMethod())) {
    return true;
}
```
{% endraw %}

범위를 더 좁히고 싶다면 preflight만 통과시킨다. preflight는 `Origin`과 `Access-Control-Request-Method` 헤더가 있는 `OPTIONS` 요청이다.

{% raw %}
```java
if (CorsUtils.isPreFlightRequest(request)) {
    return true;
}
```
{% endraw %}

허용하지 않은 Origin의 preflight는 0번에서 이미 403으로 끝난다. 그래서 인증 인터셉터가 preflight를 통과시켜도 허용 목록이 무력해지지 않는다. `HEAD`는 통과시키지 않는다. preflight는 항상 `OPTIONS`이고, `HEAD`는 `GET`과 같은 리소스 접근이라 인증이 필요하다.

---

## 테스트에 넣는 방법

허용 Origin을 설정 값으로 둔다면 두 방향을 모두 테스트한다. 처리기 단위로는 이렇게 확인할 수 있다.

{% raw %}
```java
MockHttpServletRequest request = new MockHttpServletRequest("OPTIONS", "/api/exchange");
request.addHeader(HttpHeaders.ORIGIN, "https://evil.example.com");
request.addHeader(HttpHeaders.ACCESS_CONTROL_REQUEST_METHOD, "POST");
ServletRequestPathUtils.parseAndCache(request);
MockHttpServletResponse response = new MockHttpServletResponse();

new DefaultCorsProcessor().processRequest(source.getCorsConfiguration(request), request, response);
// response.getStatus() == 403
```
{% endraw %}

`source`는 `UrlBasedCorsConfigurationSource`에 `CorsRegistry` 결과를 넣어 만든다. `CorsRegistry#getCorsConfigurations`가 protected라서 테스트용 하위 클래스로 연다.

확인할 케이스는 다음과 같다.

| 요청 | 기대 결과 |
|---|---|
| 허용 Origin의 preflight | 200, `Access-Control-Allow-Origin`이 요청 Origin 그대로 |
| 포트만 다른 Origin의 preflight | 403 |
| 허용 Origin의 preflight, 인증 헤더 없음 | 인증 인터셉터를 거쳐도 200 |
| `Origin` 없는 요청 | CORS 검사 없이 컨트롤러까지 간다 |

브라우저 개발자 도구에서는 `OPTIONS` 요청의 응답 헤더 `Access-Control-Allow-Origin`, `Access-Control-Allow-Methods`, `Vary: Origin`을 본다. `curl`로 재현할 때는 `Origin`과 `Access-Control-Request-Method` 헤더를 직접 넣는다.

```
curl -i -X OPTIONS http://localhost:8080/api/items \
  -H "Origin: http://localhost:3000" \
  -H "Access-Control-Request-Method: GET"
```

---

## 정리

| 항목 | 내용 |
|---|---|
| 처리 위치 | `addCorsMappings`의 CORS 처리는 핸들러 체인 0번 인터셉터다. 등록한 인터셉터보다 먼저 돈다 |
| 거절 | 403과 `Invalid CORS request`. 인터셉터, 컨트롤러, `@ControllerAdvice`는 실행되지 않는다 |
| 허용 | CORS 헤더를 쓰고 체인을 계속한다. preflight도 등록한 인터셉터를 거친다 |
| 인증 인터셉터 | preflight에는 인증 헤더가 없다. preflight를 통과시킨다 |
| 테스트 | 거절 Origin, 허용 Origin의 인증 없는 preflight, `Origin` 없는 요청을 넣는다 |

확인하지 못한 것도 적는다.

- 소스는 Spring Framework 7.0.10과 6.2.18만 읽었다.
- 거절 경로는 CORS 처리기 단위 테스트로 확인했다. 서블릿 컨테이너와 필터 체인을 모두 거치는 통합 테스트는 하지 않았다.
- 인증 인터셉터 문제는 실제 로컬 개발에서 겪었다. `CorsUtils.isPreFlightRequest`로 좁히는 방법은 소스를 근거로 한 제안이고, 그 서비스에는 `OPTIONS` 전체 통과로 적용했다.
