> Amazon Q

AWS ECR에서 Docker 이미지를 사용하는 것이 표준이고 가장 좋은 방법입니다.

# AWS ECR과 가장 호환되는 베이스 이미지
추천 순서:
1. amazoncorretto:17-alpine - AWS에서 제공하는 OpenJDK 배포판, 가장 호환성 좋음
2. openjdk:17-jre-slim - 경량화된 공식 OpenJDK
3. eclipse-temurin:17-jre-alpine - Eclipse Foundation의 OpenJDK

# 멀티모듈 Dockerfile 생성

## ECR 빌드 및 푸시 스크립트
