---
title: "Spring STOMP 인터셉터가 CONNECT만 검사하면 STOMP 프레임은 그대로 통과한다"
date: 2026-11-30 18:10:00 +0900
categories: ["Spring", "보안"]
tags: ["spring", "websocket", "stomp", "channelinterceptor", "인증"]
permalink: /posts/spring-stomp-인터셉터가-connect만-검사하면-stomp-프레임은-그대로-통과한다/
---

## 리뷰에서 받은 지적

WebSocket 위에서 STOMP를 쓰는 Spring 애플리케이션은 보통 `ChannelInterceptor`로 연결 시점에 인증한다. 흔한 예제 코드는 이렇게 생겼다.

{% raw %}
```java
if (StompCommand.CONNECT.equals(accessor.getCommand())) {
    // 헤더의 토큰을 검증하고, 실패하면 예외를 던진다
}
```
{% endraw %}

코드 리뷰에서 이 줄을 지적받았다. **STOMP 1.1부터(1.2 포함) 연결 명령이 두 개다.** `CONNECT`와 `STOMP`다. STOMP 1.1 명세는 서버가 `STOMP` 프레임을 `CONNECT` 프레임과 같은 방식으로 처리해야 한다고 적는다. Spring도 둘 다 연결로 처리하는데 위 조건은 `CONNECT`만 본다. 클라이언트가 첫 프레임을 `STOMP`로 보내면 인증 분기를 건너뛸 수 있다.

라이브러리 소스를 읽고, 실제 Spring 핸들러로 두 프레임을 보내 확인했다.

---

## 소스에서 본 것

Spring Framework 7.0.10 기준이다.

`spring-messaging`의 `StompCommand`는 두 명령을 같은 메시지 유형으로 묶는다.

{% raw %}
```java
// org/springframework/messaging/simp/stomp/StompCommand.java
STOMP(SimpMessageType.CONNECT),
CONNECT(SimpMessageType.CONNECT),
```
{% endraw %}

`StompCommand`에서 `SimpMessageType.CONNECT`로 매핑되는 값은 이 둘뿐이다. 서버가 보내는 `CONNECTED`는 `SimpMessageType.OTHER`다. 그래서 메시지 유형으로 판정해도 다른 명령을 연결로 잘못 잡는 일은 없다.

WebSocket 프레임을 받아 채널로 넘기는 `spring-websocket`의 `StompSubProtocolHandler`도 둘을 같이 연결로 본다.

{% raw %}
```java
// org/springframework/web/socket/messaging/StompSubProtocolHandler.java
// handleMessageFromClient 메서드 (300행)
boolean isConnect = (StompCommand.CONNECT.equals(command) || StompCommand.STOMP.equals(command));
```
{% endraw %}

외부 브로커를 쓰는 `StompBrokerRelayMessageHandler`도 같은 조건을 쓴다. 프레임워크 안에서는 `STOMP` 프레임도 완전한 연결이다. 애플리케이션의 인터셉터만 한쪽을 놓친다.

---

## 실험

Spring Boot 4.1.2(Spring Framework 7.0.10), JDK 25에서 단위 테스트로 확인했다. 서버 소켓은 띄우지 않았다. 실제 `StompSubProtocolHandler`에 WebSocket 텍스트 프레임을 넣고, 인터셉터가 붙은 inbound 채널로 무엇이 넘어가는지 봤다. 세션은 Mockito mock이다.

인터셉터는 인증 헤더가 없으면 예외를 던진다. 연결 판정 방식만 두 가지로 바꿨다.

{% raw %}
```java
boolean isConnect = checkByMessageType
        ? SimpMessageType.CONNECT.equals(accessor.getMessageType())   // 메시지 유형으로 판정
        : StompCommand.CONNECT.equals(accessor.getCommand());          // 명령으로 판정
if (isConnect && !"secret".equals(accessor.getFirstNativeHeader("Authorization"))) {
    throw new IllegalStateException("unauthorized");
}
```
{% endraw %}

{% raw %}
```java
StompSubProtocolHandler handler = new StompSubProtocolHandler();
handler.afterSessionStarted(session, inbound);
handler.handleMessageFromClient(session,
        new TextMessage(command + "\naccept-version:1.2\nhost:localhost\n\n\0"), inbound);
```
{% endraw %}

인증 헤더 없이 보낸 결과다.

| 첫 프레임 | 판정 방식 | 채널 통과 | 클라이언트가 받은 프레임 |
|---|---|---|---|
| `CONNECT` | 명령(`StompCommand.CONNECT`) | 없음 | `ERROR` |
| `STOMP` | 명령(`StompCommand.CONNECT`) | **`STOMP`** | 없음 |
| `CONNECT` | 메시지 유형(`SimpMessageType.CONNECT`) | 없음 | `ERROR` |
| `STOMP` | 메시지 유형(`SimpMessageType.CONNECT`) | 없음 | `ERROR` |

`ERROR`는 인터셉터가 던진 예외를 `StompSubProtocolHandler`가 `handleMessageFromClient` 안에서 잡아 세션으로 보낸 프레임이다. 프레임의 `message` 헤더는 `Failed to send message to ExecutorSubscribableChannel[...]`였다.

명령으로 판정하면 인증 없는 `STOMP` 프레임이 그대로 채널을 통과했다. 브로커가 붙어 있었다면 이 메시지가 연결 요청으로 처리된다. 연결 시점에만 인증하고 `SUBSCRIBE`·`SEND`에 별도 인가가 없는 애플리케이션이라면, 인증하지 않은 클라이언트가 `CONNECTED`를 받고 메시지를 주고받을 수 있다. 메시지 유형으로 판정하면 두 프레임 모두 막혔다.

---

## 고치는 방법

연결 여부는 명령이 아니라 메시지 유형으로 판정한다. STOMP가 아닌 메시지에서는 `getAccessor`가 `null`을 돌려줄 수 있으므로 `null`도 확인한다.

{% raw %}
```java
@Override
public Message<?> preSend(Message<?> message, MessageChannel channel) {
    StompHeaderAccessor accessor =
            MessageHeaderAccessor.getAccessor(message, StompHeaderAccessor.class);
    if (accessor != null && SimpMessageType.CONNECT.equals(accessor.getMessageType())) {
        // 인증. 실패하면 예외를 던진다
    }
    return message;
}
```
{% endraw %}

명령으로 쓰고 싶다면 두 명령을 모두 적는다.

{% raw %}
```java
StompCommand command = (accessor != null ? accessor.getCommand() : null);
if (StompCommand.CONNECT.equals(command) || StompCommand.STOMP.equals(command)) {
    // 인증
}
```
{% endraw %}

테스트에는 `STOMP` 프레임 케이스를 반드시 넣는다. 대부분의 클라이언트 라이브러리는 `CONNECT`를 보낸다. 그래서 `CONNECT`로만 시험하면 이 구멍은 드러나지 않는다.

---

## 정리

| 항목 | 내용 |
|---|---|
| 원인 | STOMP 1.1부터 연결 명령은 `CONNECT`와 `STOMP` 두 개다. Spring은 둘 다 `SimpMessageType.CONNECT`로 처리한다 |
| 위험 | 인터셉터가 `StompCommand.CONNECT`만 보면 `STOMP` 프레임이 인증을 건너뛸 수 있다 |
| 해결 | `SimpMessageType.CONNECT`로 판정하거나 두 명령을 모두 검사한다. `accessor`의 `null`도 확인한다 |
| 테스트 | 인증 없는 `STOMP` 첫 프레임이 막히는지 확인한다 |

확인하지 못한 것도 적는다.

- 실제 서버 소켓과 실제 브로커(simple broker, 외부 relay)는 띄우지 않았다.
- 핸들러가 채널로 넘긴 메시지만 확인했으므로, 그다음 `CONNECTED`가 실제로 돌아가는 단계는 보지 않았다.
- Spring Framework 7.0.10 한 버전만 봤다. 다른 버전의 소스는 열어 보지 않았다.
- 이 구멍이 실제 서비스에서 악용된 사례를 겪은 것은 아니다. 리뷰에서 소스로 지적된 우회 가능성을 실험으로 확인한 것이다.
