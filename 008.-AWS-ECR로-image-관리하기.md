> Amazon Q

AWS ECR에서 Docker 이미지를 사용하는 것이 표준이고 가장 좋은 방법입니다.

# AWS ECR과 가장 호환되는 베이스 이미지
추천 순서:
1. amazoncorretto:17-alpine - AWS에서 제공하는 OpenJDK 배포판, 가장 호환성 좋음
2. openjdk:17-jre-slim - 경량화된 공식 OpenJDK
3. eclipse-temurin:17-jre-alpine - Eclipse Foundation의 OpenJDK

# 멀티모듈 Dockerfile 생성

## ECR 빌드 및 푸시 스크립트
```sh
#!/bin/bash

# 설정
AWS_REGION="ap-northeast-2"
AWS_ACCOUNT_ID="YOUR_ACCOUNT_ID"
ECR_REGISTRY="${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com"

# 모듈 목록
MODULES=("chat-api" "chat-consumer" "chat-websocket")

# ECR 로그인
aws ecr get-login-password --region ${AWS_REGION} | docker login --username AWS --password-stdin ${ECR_REGISTRY}

# 각 모듈 빌드 및 푸시
for MODULE in "${MODULES[@]}"; do
    echo "Building ${MODULE}..."
    
    # Gradle 빌드
    ./gradlew :${MODULE}:bootJar
    
    # Docker 이미지 빌드
    docker build -t ${MODULE} -f ${MODULE}/Dockerfile ${MODULE}
    
    # ECR 태그
    docker tag ${MODULE}:latest ${ECR_REGISTRY}/${MODULE}:latest
    docker tag ${MODULE}:latest ${ECR_REGISTRY}/${MODULE}:$(date +%Y%m%d-%H%M%S)
    
    # ECR 푸시
    docker push ${ECR_REGISTRY}/${MODULE}:latest
    docker push ${ECR_REGISTRY}/${MODULE}:$(date +%Y%m%d-%H%M%S)
    
    echo "${MODULE} pushed successfully!"
done
```

<br/>

---

<br/>

# 트러블슈팅
## Mac에서 Docker image 생성하는데 `openjdk:17-jdk-alpine: failed to resolve source metadata for docker.io/library/openjdk:17-jdk-alpine: no match for platform in manifest: not found` 오류 발생

> 참고:
> - https://www.reddit.com/r/docker/comments/1g69dwm/error_loading_metadata_for_openjdk17jdkalpine_in/
> - https://mystudylog.tistory.com/118

<br/>

---

<br/>

```Dockerfile
# 1. 종속성 해결 및 캐싱을 위한 스테이지
FROM gradle:8.4-jdk17-alpine AS deps
WORKDIR /app
COPY build.gradle settings.gradle gradlew ./
COPY gradle ./gradle
# chat-core, chat-api, chat-websocket의 build.gradle 복사
COPY chat-core/build.gradle ./chat-core/
COPY chat-api/build.gradle ./chat-api/
COPY chat-websocket/build.gradle ./chat-websocket/
# --go-offline 옵션으로 종속성만 다운로드
RUN ./gradlew build --go-offline

# 2. 소스 코드 복사 및 애플리케이션 빌드 스테이지
FROM gradle:8.4-jdk17-alpine AS build
WORKDIR /app
# 이전 스테이지에서 캐싱된 종속성 복사
COPY --from=deps /app ./
# 전체 소스 코드 복사
COPY . .
# 애플리케이션 빌드 (테스트는 제외하여 빌드 시간 단축)
RUN ./gradlew :chat-api:build -x test

# 3. 최종 실행 이미지 생성 스테이지
FROM openjdk:17-jdk-alpine
WORKDIR /app
# 빌드된 JAR 파일만 최종 이미지에 복사
COPY --from=build /app/chat-api/build/libs/*-SNAPSHOT.jar app.jar
EXPOSE 9000
ENTRYPOINT ["java", "-jar", "app.jar"]
```
1. `deps` 스테이지:
       * 먼저 build.gradle, settings.gradle 등 빌드에 필요한 설정 파일만 복사합니다.
       * ./gradlew build --go-offline 명령을 실행하여 모든 종속성을 다운로드하고 로컬에 캐싱합니다. 소스 코드가 변경되지 않는 한 이 단계는 캐시되어 다음 빌드부터는 매우 빠르게 실행됩니다.


   2. `build` 스테이지:
       * deps 스테이지에서 캐싱된 종속성을 가져옵니다.
       * 전체 소스 코드를 복사합니다.
       * ./gradlew :chat-api:build -x test 명령으로 chat-api 모듈만 빌드합니다. (-x test 옵션으로 테스트를 건너뛰어 빌드 시간을 단축할 수 있습니다.)


   3. 최종 실행 이미지 스테이지:
       * build 스테이지에서 생성된 chat-api의 JAR 파일만 최종 이미지로 복사합니다.
       * 이를 통해 소스 코드나 빌드 도구 없이 실행에 필요한 파일만 포함하는 가볍고 보안적으로 우수한 이미지를 만들 수 있습니다.


  CI/CD 적용

  이 Dockerfile은 CI/CD 파이프라인에 매우 효율적입니다.


   * 캐싱: 소스 코드가 아닌 종속성이 변경되었을 때만 deps 스테이지가 다시 실행되므로 빌드 시간을 크게 단축할 수 있습니다.
   * 일관성: 프로젝트 루트에서 빌드하므로 로컬 환경과 CI/CD 환경에서 동일한 빌드 결과를 보장합니다.

---

> 소스 코드가 아니라 README.md만 수정되어도 CI/CD 파이프라인을 타는건지??? => 비효율적이지 않은지??