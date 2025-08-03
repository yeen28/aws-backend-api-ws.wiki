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
