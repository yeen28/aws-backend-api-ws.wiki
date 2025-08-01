
해결 방안:
1. `application.yaml`에 기본값 또는 플레이스홀더(Placeholder) 사용:  
   공통적이거나 개발 환경에서 사용할 기본값을 `application.yaml`에 정의합니다. 또는, 외부에서 값을 주입하기 위한 플레이스홀더를 사용할 수 있습니다. (예: ${DB_HOST})

2. 환경별 `application-{profile}.yaml` 파일 생성:  
   prod (운영), dev (개발) 등 각 환경에 맞는 application-prod.yaml, application-dev.yaml 파일을 만들어 해당 환경에 맞는 값을 덮어씁니다.

3. Spring Profile 활성화:  
   애플리케이션을 실행할 때 `-Dspring.profiles.active={profile}` 옵션을 주어 원하는 프로필을 활성화합니다. (예: `java -jar -Dspring.profiles.active=prod app.jar`)  
  적용 예시 (`chat-api/src/main/resources/application.yaml`):  
  기존 application.yaml의 내용을 아래와 같이 플레이스홀더를 사용하도록 변경합니다.
   ```yaml
   spring:
     datasource:
       url: jdbc:mariadb://${DB_HOST:localhost}:3306/social_chat
       username: ${DB_USER:user}
       password: ${DB_PASSWORD:password}
       driver-class-name: org.mariadb.jdbc.Driver
   ```

- ${DB_HOST:localhost}는 DB_HOST라는 이름의 환경 변수나 시스템 프로퍼티를 찾고, 만약 값이 없으면 기본값으로 localhost를 사용한다는 의미입니다.  
  이렇게 변경하면, 운영 환경에서는 애플리케이션 실행 시 DB_HOST 환경 변수를 실제 DB 호스트 주소로 설정하여 실행할 수 있습니다.
```
export DB_HOST=your-production-db-host.com
java -jar chat-api.jar
```

이 방식을 모든 application.yaml 파일에 적용하여 localhost를 플레이스홀더로 바꾸는 것이 좋습니다.