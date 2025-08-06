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

