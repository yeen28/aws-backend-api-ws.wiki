채팅 내역을 관계형 데이터베이스에서 관리할 수도 있지만 이번 프로젝트에서는 비관계형 데이터베이스(NoSQL)에서 관리하는 방법으로 진행합니다.

# DynamoDB를 사용해보자!
Amazon DynamoDB는 어떤 규모에서도 10밀리초 미만의 성능을 제공하는 key-value 및 문서 DB입니다.  
DynamoDB는 하루에 10조 개 이상의 요청을 처리할 수 있고, 초당 2,000만 개 이상의 피크 요청을 지원할 수 있다고 합니다.

그리고 DynamoDB Streams를 통해서 서버리스 이벤트 기반 애플리케이션을 구축할 수 있습니다.
> https://aws.amazon.com/ko/dynamodb/

우선, DynamoDB를 로컬에서 사용하기 위해서는 [aws cli](https://aws.amazon.com/ko/cli/)와 [DynamoDB Docker image](https://hub.docker.com/r/amazon/dynamodb-local/)를 설치해야 합니다.

> 저는 mac + multipass 환경에서 DynamoDB 도커를 실행시켰습니다.

```bash
docker pull amazon/dynamodb-local
docker run -p 8000:8000 amazon/dynamodb-local -jar DynamoDBLocal.jar -inMemory -sharedDb
```
> 혹시라도 docker image를 사용하는데 오류가 발생한다면 다음 글을 참고하시길 바랍니다.  
> https://github.com/yeen28/aws-websocket/wiki/docker-image-pull%ED%95%A0-%EB%95%8C-%EC%98%A4%EB%A5%98-%EB%B0%9C%EC%83%9D-(failed-to-verify-certificate:-x509)

---

<br/>

<h2>AWS SDK v1 보안 취약점</h2>
<p><code>com.amazonaws:aws-java-sdk-dynamodb:1.12.636</code> → <strong>AWS SDK v1</strong>이며, 오래된 버전으로 보안 취약점(CVE)이 보고된 적이 있습니다.</p>
<h3>Gradle 의존성 (AWS SDK v2 기반)</h3>
<pre><code class="language-groovy">groovy
복사편집
dependencies {
    implementation 'software.amazon.awssdk:dynamodb:2.25.8' // 최신 안정 버전 확인
}
</code></pre>
<blockquote>
<p>참고: <a href="https://mvnrepository.com/artifact/software.amazon.awssdk/dynamodb">https://mvnrepository.com/artifact/software.amazon.awssdk/dynamodb</a></p>
</blockquote>
<hr>
<h2><code>AttributeValue</code> → DynamoDB에서 저장하거나 조회하는 &quot;값(value)&quot;을 표현하는 객체</h2>
<p>DynamoDB는 자료형이 다양하고 명시적으로 구분되어야 하기 때문에 AWS SDK에서 DynamoDB는 <strong>모든 값을 JSON이 아니라, <code>AttributeValue</code>라는 객체로 감싸서 전송</strong> 합니다.</p>

메서드 | 의미 | Java 예시 | DynamoDB 자료형
-- | -- | -- | --
fromS(String) | 문자열 | "hello" | S (String)
fromN(String) | 숫자 (String 형태로 전달됨) | "123" | N (Number)
fromB(ByteBuffer) | 바이너리 | 이미지, 파일 등 | B (Binary)
fromBOOL(boolean) | 불리언 | true | BOOL
fromL(List<AttributeValue>) | 리스트 | ["a", "b", "c"] | L (List)
fromM(Map<String, AttributeValue>) | 맵 | {key1: val1, key2: val2} | M (Map)


<h3>예제</h3>
<pre><code class="language-java">Map&lt;String, AttributeValue&gt; item = new HashMap&lt;&gt;();
item.put(&quot;messageId&quot;, AttributeValue.fromS(&quot;msg-001&quot;)); // 문자열
item.put(&quot;timestamp&quot;, AttributeValue.fromN(&quot;1660000000000&quot;)); // 숫자 (String으로 전달)
item.put(&quot;isImportant&quot;, AttributeValue.fromBOOL(true)); // boolean
</code></pre>
<pre><code class="language-java">// 위 코드는 DynamoDB에 다음과 같은 항목(Item)을 저장
{
  &quot;messageId&quot;: { &quot;S&quot;: &quot;msg-001&quot; },
  &quot;timestamp&quot;: { &quot;N&quot;: &quot;1660000000000&quot; },
  &quot;isImportant&quot;: { &quot;BOOL&quot;: true }
}
</code></pre>
<h2>조회 시에도 AttributeValue로 리턴됨</h2>
<pre><code class="language-java">GetItemResponse response = dynamoDbClient.getItem(request);
Map&lt;String, AttributeValue&gt; item = response.item();

String messageId = item.get(&quot;messageId&quot;).s(); // 문자열 가져오기
Long timestamp = Long.parseLong(item.get(&quot;timestamp&quot;).n()); // 숫자 가져오기
Boolean isImportant = item.get(&quot;isImportant&quot;).bool(); // 불리언 가져오기
</code></pre>
<ul>
<li><code>.s()</code> → 문자열 가져오기</li>
<li><code>.n()</code> → 숫자 (문자열 형태) 가져오기</li>
<li><code>.bool()</code> → boolean 가져오기</li>
</ul>

<br/>

---

<br/>

Java 애플리케이션에서 AWS DynamoDB를 사용할 때 **IAM 역할 기반 인증**을 사용하는 것이 보안과 운영 측면에서 매우 중요합니다.

## ✅ 1. IAM 역할을 사용하는 것을 권장하는 이유

### 💡 이유 1: **보안상 안전**

* `accessKeyId`와 `secretAccessKey`는 **노출되면 누구나 해당 AWS 계정 자원에 접근**할 수 있습니다.
* 특히 GitHub, 로그, 환경변수, S3 등에 유출되기 쉽습니다.
* 반면, IAM 역할은 **키를 직접 다루지 않으며**, AWS 내부에서 임시 자격증명을 자동으로 발급받습니다.

### 💡 이유 2: **자격증명 자동 회전**

* IAM 역할을 사용하면 AWS가 **주기적으로 임시 토큰을 자동으로 회전**합니다.
  (보통 1시간 주기로 갱신)
* 따라서 키 만료, 키 회전 등 관리를 직접 하지 않아도 됩니다.

### 💡 이유 3: **환경에 따라 자동 적용**

* EC2, ECS, EKS, Lambda, Fargate 등에서 애플리케이션이 실행 중이라면,
  해당 인스턴스에 연결된 IAM 역할이 자동으로 적용됩니다.

### 💡 이유 4: **원칙 기반 접근 제어 (Least Privilege)**

* 각 애플리케이션이 꼭 필요한 리소스에만 접근하도록 세밀하게 권한을 제한할 수 있습니다.

---

## ✅ 2. IAM 역할 기반 구성 방법 (Java + SpringBoot)

### 🎯 목표

SpringBoot 애플리케이션에서 AWS SDK를 통해 **accessKey 없이 IAM 역할로 DynamoDB를 사용**하도록 구성

---

### ✅ (1) AWS 측 구성

#### 🔹 A. IAM Role 생성

* `IAM > 역할(Role) > 역할 생성`에서
* **신뢰할 수 있는 엔터티**:

  * EC2/ECS/EKS 환경이면 해당 서비스 선택
* **권한 정책 추가**:

  * 예시: `AmazonDynamoDBFullAccess` 또는 최소 권한 정책

```json
{
  "Effect": "Allow",
  "Action": [
    "dynamodb:GetItem",
    "dynamodb:PutItem",
    "dynamodb:UpdateItem",
    "dynamodb:DeleteItem",
    "dynamodb:Query",
    "dynamodb:Scan"
  ],
  "Resource": "arn:aws:dynamodb:ap-northeast-2:123456789012:table/YourTableName"
}
```

#### 🔹 B. EKS 환경이라면?

* `IRSA(IAM Roles for Service Accounts)`를 사용해야 합니다.
* 즉, Kubernetes `ServiceAccount`에 IAM 역할을 연결해야 합니다.

→ 원하시면 IRSA 설정도 따로 안내드릴게요.

---

### ✅ (2) Java 코드 및 설정

#### 🔹 A. `application.yml`이나 `application.properties`에서 **키 설정 생략**

```yaml
cloud:
  aws:
    credentials:
      access-key:  # 생략
      secret-key:  # 생략
    region:
      static: ap-northeast-2
```

또는 아예 `cloud.aws.credentials` 섹션 자체를 제거해도 됩니다.

#### 🔹 B. AWS SDK가 자동으로 IAM 역할 사용

아래처럼 AWS SDK 기본 클라이언트를 생성하면,
IAM 역할이 자동 적용되어 인증됩니다.

```java
AmazonDynamoDB dynamoDBClient = AmazonDynamoDBClientBuilder.standard()
    .withRegion(Regions.AP_NORTHEAST_2)
    .build();
```

→ 따로 accessKey/secretKey를 명시하지 않아도 됩니다.
→ **EC2, ECS, EKS 등에서 실행 중인 애플리케이션이라면 자동으로 IAM Role을 사용합니다.**

---

### 🔒 보안 요약

| 방식                  | 보안 수준 | 특징                         |
| ------------------- | ----- | -------------------------- |
| accessKey/secretKey | ❌ 위험  | 키 유출 시 계정 위협               |
| IAM Role            | ✅ 안전  | 키 저장 불필요, 자동 갱신, 리소스 제한 가능 |

---

## ✅ 결론

* **accessKey/secretKey는 가급적 사용하지 마세요**.
* 운영환경 (EKS/EC2 등)에서는 **IAM 역할 기반 인증**을 사용하는 것이 **보안과 유지보수 모두에 유리**합니다.
* Java SDK나 Spring Cloud AWS는 **IAM 역할을 자동으로 감지하고 사용**합니다.

---

<br/>

# Sort Key로 messageId를 쓰는 것에 대한 생각

* **장점**

  1. `messageId`가 `Instant.now()`(시간) + UUID로 구성되어 있으니 **시간순 정렬**이 자동으로 됩니다.
  2. 같은 클럽 ID(PartitionKey) 안에서 채팅 메시지를 **시간순 조회**하는 경우 DynamoDB에서 바로 `Query` 가능.
  3. 중복 방지를 위해 UUID를 붙여서 Unique 보장.

* **주의할 점**

  1. DynamoDB Sort Key는 문자열 기준으로 정렬합니다. ISO-8601 포맷(`Instant.toString()` = `2025-08-12T06:35:14Z`)은 문자열 정렬 시 시간 순서와 동일하므로 적합.
  2. 단일 메시지를 조회하려면 **PK + SK** 조합이 필요하므로, messageId만으로는 조회 불가 → clubId(PartitionKey)도 같이 알아야 함.

     * 예: `QueryConditional.keyEqualTo(k -> k.partitionValue(clubId).sortValue(messageId))`
  3. messageId에 시간 + UUID를 쓰는 방식은 **페이지네이션**과 시간 범위 조회(`begins_with` / `between`)에도 좋음.

# 메시지 단 건 조회

DynamoDB에서 **단일 레코드 조회**의 Best Practice:
* PartitionKey + SortKey 모두 지정 (`GetItem`) → 가장 빠름.
* 따라서 단건 조회는 `clubId`와 `messageId` 둘 다 알고 있어야 합니다.

```java
public ChatMessage findOneByClubIdAndMessageId(long clubId, String messageId) {
    DynamoDbTable<ChatMessage> table =
            enhancedClient.table(TABLE_NAME, TableSchema.fromBean(ChatMessage.class));

    return table.getItem(r -> r
            .key(k -> k.partitionValue(clubId).sortValue(messageId))
    );
}
```

# 메시지 내용 단어 검색

여기서 중요한 점:
* DynamoDB는 기본적으로 **부분 문자열 검색**이나 **전방 일치 외의 LIKE 검색**을 지원하지 않습니다.
* `begins_with`는 지원하지만, 메시지 본문은 보통 길고 다양해서 효과 제한적.
* 전체 텍스트 검색하려면 **DynamoDB Streams + OpenSearch**(또는 Elasticsearch) 조합을 쓰는 게 일반적입니다.

## 구현 방안
1. **간단한 방법 (비효율적, 소규모 데이터만)**

   * `Scan` + `contains()` 조건 필터
   * 단점: 파티션 전부 읽어야 하므로 큰 테이블에서 비싸고 느림.

   ```java
   public List<ChatMessage> searchMessagesByContent(String keyword) {
       DynamoDbTable<ChatMessage> table =
               enhancedClient.table(TABLE_NAME, TableSchema.fromBean(ChatMessage.class));

       return table.scan(r -> r
               .filterExpression("contains(message, :keyword)")
               .expressionValues(Map.of(":keyword", AttributeValue.fromS(keyword)))
       ).items().stream().toList();
   }
   ```

2. **실무 권장 방법**
   * DynamoDB Streams로 메시지 삽입/수정 이벤트를 캡처
   * OpenSearch에 색인
   * OpenSearch에서 전문 검색(full-text search) 수행
   * 장점: 빠르고 유연한 검색 가능, 대량 데이터에서도 확장성 유지.

# 내 생각 정리
* SortKey로 `messageId`(시간+UUID) 쓰는 건 현재 요구사항에 **아주 적합**합니다.
* 단건 조회 → **PK+SK 조합**으로 `GetItem` 쓰는 게 맞습니다.
* 메시지 본문 키워드 검색은 DynamoDB 단독으로는 한계가 크고, **OpenSearch 연계**를 추천합니다.
  개발 초기에는 `Scan + contains()`로 시작하고, 데이터가 커지면 OpenSearch로 이전하는 식이 현실적입니다.

원하시면 지금 구조를 기반으로
* PK+SK 단건 조회 메서드
* PK 기준 전체 메시지 조회 (시간순 정렬)
* 본문 키워드 검색(Scan 방식)
  세 가지를 바로 쓸 수 있는 `ChatMessageRepository` 완성 코드를 작성해드릴 수 있습니다.
  그렇게 하면 API에서 그대로 호출 가능하게 됩니다.

---

## 1. 현재 구조에서 messageId의 생성 흐름

* BE에서 메시지를 저장할 때:

  ```java
  messageId = String.format("%s#%s", Instant.now().toString(), UUID.randomUUID())
  ```

  이 값은 FE가 알 방법이 없습니다. (FE는 messageId를 직접 생성하지 않음)
* 따라서 BE → FE로 메시지 응답을 내려줄 때 **messageId 포함**을 반드시 해줘야 합니다.
* FE는 그 messageId를 채팅 리스트나 히스토리에 같이 저장해두면 됩니다.

---

## 2. FE에서 messageId 전달 가능한 시나리오

1. **실시간 채팅(WebSocket)**

   * BE에서 메시지를 저장하고 → 저장된 메시지를 `messageId` 포함해서 WebSocket 이벤트로 FE에 브로드캐스트.
   * FE는 이 messageId를 메시지 객체에 저장.
   * 단건 조회 시 API 호출에 포함.

2. **채팅 히스토리 API**

   * `/clubs/{clubId}/messages` 호출 시 응답 JSON에 messageId를 포함.
   * FE는 이걸 UI에 숨겨서 보관하거나 필요 시 전달.

---

## 3. FE에서 messageId를 전달 못 하는 경우

* messageId가 FE 쪽에서 전혀 내려오지 않으면, FE는 알 수 없습니다.
* 이 경우 단건 조회는 **메시지 본문 + 작성 시간 + 작성자** 등을 조합해서 찾는 수밖에 없지만,
  DynamoDB에서는 이게 비효율적(Scan 필요)입니다.

---

## 4. 추천

* BE 저장 로직 → messageId 생성 후 **저장 + 응답**.
* 모든 메시지 객체에 `messageId` 포함해서 FE에 내려줌.
* FE가 이를 로컬 상태나 DB에 저장해두고, 단건 조회 API 호출 시 그대로 전달.

---

💡 결론
**FE가 messageId를 전달 가능하게 하려면, messageId를 메시지 생성 시점에 BE에서 FE로 내려줘야 합니다.**
이걸 안 하면 FE는 messageId를 절대 알 수 없습니다.

---

원하면 제가 현재 `ChatMessage` 저장 로직에

* messageId 생성
* API 응답에 포함
* WebSocket 브로드캐스트 시 포함
  까지 붙여서 FE가 자동으로 받을 수 있게 설계안을 그려드릴까요?
  그렇게 하면 FE가 messageId 기반 단건 조회를 바로 할 수 있습니다.
