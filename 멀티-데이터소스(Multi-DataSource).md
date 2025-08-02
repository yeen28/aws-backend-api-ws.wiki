# Spring Boot 환경에서 멀티 데이터소스(Multi DataSource) 구성을 위한 설정 클래스 => `ChatDataSourceConfig.java`
`ChatDataSourceConfig`는 `chat` 관련 JPA 레포지토리들이 사용하는 별도의 <strong>데이터소스, 엔티티 매니저, 트랜잭션 매니저</strong>를 정의합니다.

---

### 📦 클래스 전체 설명
```java
@Configuration
@EnableTransactionManagement
@EnableJpaRepositories(
    entityManagerFactoryRef = "chatEntityManagerFactory",
    transactionManagerRef = "chatTransactionManager",
    basePackages = {"com.nameless.social.api.repository.chat"}
)
public class ChatDataSourceConfig { ... }
```

- `@Configuration`: 이 클래스가 Spring 설정 클래스임을 나타냅니다.
- `@EnableTransactionManagement`: 트랜잭션 처리를 활성화합니다. (`@Transactional` 사용 가능)
- `@EnableJpaRepositories`:
  - 이 설정은 <code inline="">com.nameless.social.api.repository.chat</code> 경로의 JPA Repository 들이
    - <code inline="">chatEntityManagerFactory</code>를 통해 생성된 엔티티 매니저 팩토리를 사용하고,
    - <code inline="">chatTransactionManager</code> 트랜잭션 매니저를 사용하도록 연결합니다.
  - 즉, 이 repository들은 <strong>chat 데이터소스</strong>를 기반으로 동작하게 됩니다.

---

### 🔧 데이터소스 프로퍼티 설정
```java
@Primary
@Bean
@ConfigurationProperties("spring.chat-datasource")
public DataSourceProperties chatDataSourceProperties() {
    return new DataSourceProperties();
}
```

<ul>
<li>
<p><code inline="">@ConfigurationProperties("spring.chat-datasource")</code>:</p>
<ul>
<li>
<p><code inline="">application.yml</code> 또는 <code inline="">application.properties</code>에 정의된</p>
<pre><code class="language-yaml">spring:
  chat-datasource:
    url: jdbc:mysql://...
    username: ...
    password: ...
</code></pre>
<p>등의 정보를 자동으로 바인딩해줍니다.</p>
</li>
</ul>
</li>
<li>
<p><code inline="">DataSourceProperties</code> 객체는 이후 <code inline="">DataSource</code>를 생성할 때 사용됩니다.</p>
</li>
<li>
<p><code inline="">@Primary</code>:</p>
<ul>
<li>
<p>동일 타입의 Bean이 여러 개 있을 때, 이 Bean을 기본으로 사용하도록 지정합니다.</p>
</li>
<li>
<p>예: <code inline="">DataSourceProperties</code> 타입의 Bean이 다른 설정에도 있을 경우 이걸 기본값으로 사용.</p>
</li>
</ul>
</li>
</ul>
<hr>
<h3>💧 데이터소스 생성</h3>
<pre><code class="language-java">@Primary
@Bean
public DataSource chatDataSource(@Qualifier("chatDataSourceProperties") DataSourceProperties chatDataSourceProperties) {
    return chatDataSourceProperties.initializeDataSourceBuilder().build();
}
</code></pre>
<ul>
<li>
<p><code inline="">DataSourceProperties</code>로부터 실제 JDBC 연결에 사용할 <code inline="">DataSource</code> 객체를 생성합니다.</p>
</li>
<li>
<p><code inline="">initializeDataSourceBuilder().build()</code>는 내부적으로 HikariDataSource 등을 생성합니다.</p>
</li>
<li>
<p><code inline="">@Qualifier</code>는 어떤 Bean을 주입할지 명시합니다 (여기선 위에서 만든 <code inline="">chatDataSourceProperties</code>).</p>
</li>
</ul>
<hr>
<h3>🏗️ EntityManagerFactory 생성</h3>
<pre><code class="language-java">@Primary
@Bean
public LocalContainerEntityManagerFactoryBean chatEntityManagerFactory(
        EntityManagerFactoryBuilder builder, @Qualifier("chatDataSource") DataSource chatDataSource) {
    return builder
            .dataSource(chatDataSource)
            .packages("com.nameless.social.api.model.chat")
            .persistenceUnit("chat")
            .build();
}
</code></pre>
<ul>
<li>
<p><code inline="">EntityManagerFactory</code>는 JPA의 핵심으로, 실제 DB 작업을 처리할 <code inline="">EntityManager</code>를 생성합니다.</p>
</li>
<li>
<p><code inline="">.dataSource(chatDataSource)</code> → 이 팩토리는 위에서 만든 chat용 데이터소스를 사용합니다.</p>
</li>
<li>
<p><code inline="">.packages(...)</code> → JPA가 사용할 Entity 클래스들의 패키지를 지정합니다.</p>
</li>
<li>
<p><code inline="">.persistenceUnit("chat")</code> → 이 EntityManagerFactory의 이름을 지정합니다 (JPA 내부 설정 시 사용됨).</p>
</li>
</ul>
<hr>
<h3>💼 트랜잭션 매니저 생성</h3>
<pre><code class="language-java">@Primary
@Bean
public PlatformTransactionManager chatTransactionManager(
        @Qualifier("chatEntityManagerFactory") LocalContainerEntityManagerFactoryBean chatEntityManagerFactory) {
    return new JpaTransactionManager(chatEntityManagerFactory.getObject());
}
</code></pre>
<ul>
<li>
<p>트랜잭션을 관리할 수 있는 <code inline="">JpaTransactionManager</code>를 생성합니다.</p>
</li>
<li>
<p><code inline="">chatEntityManagerFactory.getObject()</code> → EntityManagerFactory로부터 트랜잭션 매니저를 구성합니다.</p>
</li>
<li>
<p>이 트랜잭션 매니저는 위의 JPA 레포지토리들과 연결됩니다.</p>
</li>
</ul>
<hr>
<h3>🧩 이 설정이 필요한 이유는?</h3>
<p>Spring Boot 기본 설정에서는 하나의 데이터소스만 사용합니다.<br>
그러나 채팅, 로그, 결제 등의 도메인이 별도 데이터베이스로 분리된 경우:</p>
<ul>
<li>
<p>도메인마다 다른 DataSource + Entity + Repository를 사용해야 하므로</p>
</li>
<li>
<p>각각의 DataSource 설정을 커스터마이징해 줄 필요가 있습니다.</p>
</li>
</ul>
<hr>
<h3>🗂 전체 구성 요약</h3>

컴포넌트 | 역할
-- | --
chatDataSourceProperties | 설정 파일(spring.chat-datasource)에서 DB 접속 정보를 읽음
chatDataSource | 실제 DB 커넥션을 담당
chatEntityManagerFactory | JPA가 사용할 엔티티 매니저 팩토리 생성
chatTransactionManager | 트랜잭션 관리
@EnableJpaRepositories | 위 설정들과 연결하여 레포지토리 구성

---

# JPA 사용할 때 주의할 점!
이 프로젝트에서는 User DB와 Group DB가 각각 다른 서버에 존재합니다. 즉, User Entity와 Group Entity가 물리적으로 분리된 DB에 저장됩니다. 그리고 한 명의 user는 여러 개의 group에 존재할 수 있습니다.

<mark>**JPA의 `@OneToMany`, `@ManyToOne` 같은 연관관계는 하나의 데이터 소스(Datasource)와 하나의 트랜잭션 내에서 동작**</mark>하는 것을 가정합니다. `User`를 조회하는 `EntityManager`는 UserDB에만 연결되어 있으므로, `chatRooms` 필드를 로딩하려고 할 때 `ChatDB`에 있는 `ChatRoomUser` 테이블을 찾을 수 없어 오류가 발생합니다.

그러므로, 저는 **"애플리케이션 단에서 조합"**해서 해결할 예정입니다.

<br/>

---

<br/>

# JPA에서 `@Transient`를 사용하는 이유
`@Transient` 어노테이션을 사용하는 이유는 JPA(ORM 프레임워크)에게는 정보를 숨기면서, 개발자가 사용하는 애플리케이션 코드(객체) 세상에서는 그 필드를 계속 사용하고 싶기 때문입니다.

## `@Transient`를 쓰지 않는 경우
```java
// UserService.java
public UserProfileDto getUserProfile(Long userId) {
    // 1. UserDB에서 User 정보 조회
    User user = userRepository.findById(userId)
        .orElseThrow(() -> new CustomException(ErrorCode.USER_NOT_FOUND));
     
    // 2. ChatDB에서 이 유저가 속한 채팅방 정보 조회
    List<ChatRoomUser> chatRoomUsers = chatRoomUserRepository.findByUserId(userId); // 별도의 Repository 사용
     
    // 3. DTO를 만들어서 두 정보를 합쳐서 반환
    UserProfileDto dto = new UserProfileDto();
    dto.setUserId(user.getId());
    dto.setUsername(user.getName());
    dto.setChatRooms(convertChatRoomUserToDto(chatRoomUsers)); // DTO 변환
    
    return dto;
}
```

## `@Transient`를 사용해서 필드를 남겨두는 경우
```java
// User.java
@Entity
public class User {
    // ... DB에 매핑되는 다른 필드들 ...

    @Transient
    private List<ChatRoomUser> chatRooms; // JPA는 이 필드를 무시함

    // Getter, Setter...
}
```

그리고 UserService의 로직을 이렇게 구성할 수 있습니다.
```java
// UserService.java
public UserProfileDto getUserProfile(Long userId) {
    // 1. UserDB에서 User 정보 조회
    User user = userRepository.findById(userId)
        .orElseThrow(() -> new CustomException(ErrorCode.USER_NOT_FOUND));

    // 2. ChatDB에서 채팅방 정보 조회
    List<ChatRoomUser> chatRoomUsers = chatRoomUserRepository.findByUserId(userId);

    // 3. 조회한 정보를 User 객체에 채워넣음
    user.setChatRooms(chatRoomUsers); // <-- 이 부분이 핵심입니다.

    // 4. 이제 'user' 객체는 완전한 정보를 가짐. 이 객체를 DTO로 변환하거나 다른 로직에 전달
    return convertUserToDto(user);
}
```

## @Transient를 사용하는 이유 (장점)
1. 객체지향적 모델링 유지: 비록 데이터는 다른 DB에 있지만, 애플리케이션의 논리적 모델 관점에서는 User가 ChatRoom 목록을 가지는 것이 자연스럽습니다. @Transient를 통해 이 논리적 관계를 객체 모델에 표현할 수 있습니다. user 객체 하나만으로 해당 유저의 모든 정보를 표현하는 '완전한' 객체를 만들 수 있습니다.

2. 데이터 전달의 편의성: 여러 데이터를 DTO로 변환하거나 다른 서비스 계층으로 전달할 때, user 객체와 chatRoomUsers 리스트를 각각 따로 들고 다니는 것보다, 모든 정보가 채워진 user 객체 하나만 전달하는 것이 훨씬 깔끔하고 편리합니다.

3. 명시적인 의사소통: @Transient는 다른 개발자에게 "이 필드는 우리 User 모델의 일부이지만, 데이터베이스의 users 테이블 컬럼에는 저장되지 않는 필드야"라는 의도를 명확하게 전달하는 주석과 같은 역할을 합니다.

결론적으로, `@Transient` 사용은 객체지향 설계를 유지하고, 데이터를 다루는 코드의 편의성과 가독성을 높이기 위한 선택입니다.  
애플리케이션의 규모가 커지고 객체 모델의 역할이 중요해질수록 `@Transient`를 활용하는 것이 더 나은 설계가 될 수 있습니다.
