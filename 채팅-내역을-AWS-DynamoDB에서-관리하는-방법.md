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

