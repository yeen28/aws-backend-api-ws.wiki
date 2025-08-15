보통은 **중앙화된 메시지 브로커**나 **세션 스티키(Sticky Session)** 설정 덕분입니다.

## 1. 기본 원리

WebSocket(STOMP 포함)은 TCP 연결을 기반으로 하므로, 클라이언트가 연결된 **같은 Pod**로 계속 요청이 가야만 세션이 유지돼요.
Pod이 여러 개면 로드밸런서가 라운드로빈으로 분산해 버리면 세션이 깨집니다.

## 2. 그런데 왜 잘 동작하냐?

다음 중 하나 이상이 적용됐을 가능성이 큽니다.

### **(1) 세션 스티키(Session Affinity)**

* AWS ALB Ingress Controller는 `stickiness.enabled=true` 설정 시
  \*\*ELB 스티키 세션(쿠키 기반)\*\*을 사용합니다.
* 한 번 연결된 WebSocket 세션은 같은 Pod로 계속 라우팅되므로 문제 없이 동작합니다.

```
alb.ingress.kubernetes.io/target-group-attributes: stickiness.enabled=true,stickiness.lb_cookie.duration_seconds=86400
```

---

### **(2) 메시지 브로커 공유**

* Spring STOMP를 `enableSimpleBroker()`가 아닌
  `enableStompBrokerRelay()`로 RabbitMQ, ActiveMQ 같은 **외부 브로커**와 연결했다면,
  Pod끼리 직접 메시지를 주고받지 않고,
  **브로커를 통해 전달**되므로 Pod가 여러 개여도 메시지 전달이 잘 됩니다.
* 이 경우는 세션 스티키가 없어도 정상 동작합니다.

---

### **(3) 소켓 핸드셰이크만 LB 거치고 이후는 직접 통신**

* 일부 환경에서는 WebSocket 업그레이드 이후 LB가 단일 백엔드 연결을 유지하므로,
  Pod가 2개라도 실제로는 연결이 분산되지 않습니다.

---

## 3. 어떻게 확인할 수 있나?

* **Ingress / Service 설정 확인**

  ```bash
  kubectl describe ingress your-ingress
  kubectl describe svc your-service
  ```

  → ALB stickiness 속성 여부, `sessionAffinity: ClientIP` 여부 체크.
* **Spring WebSocket 설정 확인**
  → `enableSimpleBroker` vs `enableStompBrokerRelay`.
* **브로커 사용 여부**
  RabbitMQ나 Kafka 브로커가 있다면 Pod 개수와 무관하게 메시지가 동작.

---

📌 **정리**
EKS에서 Pod 2개여도 STOMP 메시지가 잘 받는 이유는
대부분 **외부 브로커를 쓰거나** **세션 스티키를 켜둔 상태**이기 때문입니다.
외부 브로커 없이 `SimpleBroker`만 쓰면서 세션 스티키도 꺼져 있다면,
Pod이 2개일 때 메시지 전달이 끊기는 문제가 바로 발생합니다.
