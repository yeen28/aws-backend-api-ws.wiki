확장 가능하고 빠르게 개발할 수 있는 서버리스 아키텍처가 가장 적합합니다.

# Node.js와 AWS 서버리스를 활용한 그룹 채팅 아키텍처
이 아키텍처는 AWS의 관리형 서비스(Managed Service)를 최대한 활용하여 인프라 관리 부담을 줄이고, 비즈니스 로직 개발에 집중할 수 있도록 합니다.

주요 AWS 서비스:
1. API Gateway (WebSocket API): 클라이언트(웹/앱)와 서버 간의 실시간 양방향 통신을 담당합니다. 연결 관리, 메시지 라우팅 등의 기능을 제공합니다.
2. AWS Lambda: 실제 비즈니스 로직을 수행하는 서버리스 컴퓨팅 서비스입니다. WebSocket 연결/해제, 메시지 전송 및 처리 등의 로직이 Lambda 함수로 작성됩니다.
3. Amazon Cognito: 사용자 인증 및 권한 부여를 처리합니다. 회원가입, 로그인, 사용자 풀 관리를 담당하여 안전한 API 접근을 보장합니다.
4. Amazon DynamoDB: 모든 채팅 메시지를 저장하는 NoSQL 데이터베이스입니다. 빠르고 유연하며, 채팅 데이터 저장에 적합합니다.
5. DynamoDB Streams: DynamoDB 테이블의 모든 변경사항(채팅 메시지 생성/수정/삭제)을 실시간으로 캡처하는 이벤트 스트림입니다. "DB 이벤트 캡처" 요구사항을 충족합니다.

## 동작 흐름

```
    1                                +--------------------------+
    2                                |      Amazon Cognito      |
    3                                | (User Authentication)    |
    4                                +-------------+------------+
    5                                              | (JWT Token)
    6                                              |
    7 [Client] <----(WebSocket)----> [API Gateway] ----> [AWS Lambda Functions]
    8                                      ^                    |
    9                                      | (Push Message)     | (Save Message)
   10                                      |                    v
   11 +------------------------------------+----------+  +-----------------+
   12 | AWS Lambda (Fan-out from Stream) <----[Stream]<--|  Amazon DynamoDB  |
   13 +------------------------------------+          +-----------------+
```

1. 사용자 인증:
* 클라이언트는 Cognito를 통해 로그인하고 JWT(JSON Web Token)를 발급받습니다.

2. WebSocket 연결:
* 클라이언트는 발급받은 JWT를 가지고 API Gateway WebSocket에 연결($connect)을 요청합니다.
* API Gateway는 Lambda 함수를 트리거하여 JWT의 유효성을 검사하고, 유효하다면 connectionId와 userId를 DynamoDB의 Connections 테이블에 저장합니다.

3. 메시지 전송:
* 클라이언트가 그룹 채팅에 메시지를 보냅니다 (sendMessage 라우트).
* API Gateway는 이 메시지를 받아 Lambda 함수로 전달합니다.
* Lambda 함수는 메시지(내용, 보낸 사람, 그룹 ID)를 DynamoDB의 Messages 테이블에 저장합니다.

4. 메시지 팬아웃 (Fan-out):
* Messages 테이블에 새 메시지가 저장되면, DynamoDB Stream이 이 변경을 감지하고 새로운 Lambda 함수(fanout-lambda)를 트리거합니다.
* fanout-lambda는 해당 그룹에 속한 모든 사용자를 조회합니다.
* Connections 테이블에서 각 사용자의 connectionId를 찾아냅니다.
* API Gateway의 관리 API를 사용하여 해당 connectionId로 모든 그룹 멤버에게 실시간으로 메시지를 푸시(전송)합니다.

## 이 아키텍처의 장점
* 빠른 개발: Cognito, API Gateway 등 관리형 서비스를 사용해 인증, 실시간 통신 인프라를 직접 구축할 필요가 없습니다.
* 높은 확장성: 모든 서비스가 사용량에 따라 자동으로 확장되므로 사용자가 늘어나도 안정적인 서비스가 가능합니다.
* 비용 효율성: 사용한 만큼만 비용을 지불하는 서버리스 모델이라 초기 비용 부담이 적습니다.
* 분리된 구조: 메시지를 저장하는 로직과 다른 사용자에게 전송하는 로직이 DynamoDB Stream을 통해 분리되어 있어, 시스템이 더 안정적이고 유연합니다.