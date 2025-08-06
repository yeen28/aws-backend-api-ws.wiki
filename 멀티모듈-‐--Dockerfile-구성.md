```dockerfile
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

이 Dockerfile은 **Gradle 기반의 멀티모듈 Spring Boot 프로젝트**를 위한 **3단계 멀티 스테이지 빌드** 구조입니다.
목표는 최종적으로 **가볍고 효율적인 실행 이미지를 생성**하는 것입니다.

## ✅ 전체 구조 요약

| 단계  | 이름      | 목적                             |
| --- | ------- | ------------------------------ |
| 1단계 | `deps`  | 의존성 캐싱 및 다운로드 (`--go-offline`) |
| 2단계 | `build` | 전체 소스 복사 및 애플리케이션 빌드           |
| 3단계 | 실행 이미지  | 최종 JAR만 포함된 가벼운 Java 런타임 환경    |

---

## 📦 1단계: `deps` – 종속성 캐싱

```dockerfile
FROM gradle:8.4-jdk17-alpine AS deps
WORKDIR /app
COPY build.gradle settings.gradle gradlew ./
COPY gradle ./gradle
COPY chat-core/build.gradle ./chat-core/
COPY chat-api/build.gradle ./chat-api/
COPY chat-websocket/build.gradle ./chat-websocket/
RUN ./gradlew build --go-offline
```

### ✅ 목적

* Gradle의 의존성들을 먼저 다운로드하여 캐싱합니다.
* `--go-offline`은 인터넷 없이도 빌드 가능하도록 모든 의존성을 로컬로 받아옵니다.
* 전체 프로젝트를 복사하지 않고 **필요한 `build.gradle` 파일만 복사**하여, 변경이 없으면 이 단계가 캐시되어 이후 빌드 속도를 빠르게 유지합니다.

### 📌 주의점

* 이 단계는 **코드가 아니라 의존성 다운로드에만 초점**을 맞춥니다.
* 멀티모듈이므로 각 모듈(`chat-core`, `chat-api`, `chat-websocket`)의 `build.gradle`도 복사해줘야 종속성이 정확히 내려옵니다.

---

## 🛠️ 2단계: `build` – 전체 소스 복사 및 빌드

```dockerfile
FROM gradle:8.4-jdk17-alpine AS build
WORKDIR /app
COPY --from=deps /app ./
COPY . .
RUN ./gradlew :chat-api:build -x test
```

### ✅ 목적

* 소스 코드 전체 복사
* 실제 빌드 수행 (여기서는 `chat-api` 모듈만 빌드)
* 테스트는 제외해서 속도 향상 (`-x test`)

### 📌 빌드 대상이 `chat-api`인 이유?

* 이 프로젝트는 멀티모듈이며, 실제 실행 주체는 `chat-api`임.
* `chat-api`가 다른 모듈 (`chat-core`, `chat-websocket`)을 의존하고 있으므로 `chat-api`만 빌드하면 전체가 포함됨.

---

## 🏃‍♂️ 3단계: 실행 이미지 – 경량 런타임

```dockerfile
FROM openjdk:17-jdk-alpine
WORKDIR /app
COPY --from=build /app/chat-api/build/libs/*-SNAPSHOT.jar app.jar
EXPOSE 9000
ENTRYPOINT ["java", "-jar", "app.jar"]
```

### ✅ 목적

* 빌드된 JAR 파일만 가져와 실행 환경을 구성
* Gradle, 소스 코드 등은 포함하지 않음 → **이미지 사이즈 최소화**
* 실행 포트는 `9000` (Spring Boot의 서버 포트로 추정)

### 📌 장점

* **경량 실행 환경**을 제공
* 보안적으로도 더 안전 (소스코드 노출 없음)
* 캐시가 잘 분리되어 있어 재빌드시 빠름

---

## 📦 전체 흐름 시각화

```text
┌────────────┐
│  deps 단계 │  ← 종속성 캐시 (빠른 빌드를 위한 분리)
└────┬───────┘
     │
┌────▼───────┐
│ build 단계 │  ← 전체 소스 복사 & 실제 빌드
└────┬───────┘
     │
┌────▼──────────────┐
│ 실행 이미지 생성   │  ← 실행에 필요한 JAR만 포함
└───────────────────┘
```

---

## ✅ 개선 가능 포인트 (선택사항)

| 개선 제안                  | 설명                                                     |
| ---------------------- | ------------------------------------------------------ |
| `build --no-daemon` 추가 | 빌드 시 데몬 비활성화하여 Docker 환경에 더 적합                         |
| `.dockerignore` 설정     | `.git`, `*.class`, `.gradle` 등 제외하여 이미지 최적화            |
| `--build-arg`로 모듈 지정   | 빌드할 모듈을 유동적으로 조정 가능 (예: `--build-arg module=chat-api`) |
| Health Check           | Dockerfile에 `HEALTHCHECK` 옵션 추가 고려                     |

---

## ✅ 결론

이 Dockerfile은 **멀티모듈 + Gradle + 경량 실행**이라는 상황에 잘 맞게 구성되어 있습니다.
의존성 캐싱 → 빌드 → JAR 추출 → 실행이라는 이상적인 구조로 설계되어 있으며,
Spring Boot 애플리케이션을 Docker로 배포할 때 **속도, 용량, 유지보수 측면에서 모두 적절한 방식**입니다.

