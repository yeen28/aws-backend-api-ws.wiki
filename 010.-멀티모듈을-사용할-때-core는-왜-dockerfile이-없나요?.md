## chat-core 모듈에 Dockerfile이 없는 이유
chat-core 모듈은 다른 애플리케이션(chat-api, chat-websocket)들이 공통으로 사용하는 코드(예: 데이터 모델(Entity), DTO, 공용 Repository 인터페이스 등)를 담고 있는 라이브러리(library) 또는 공통(common) 모듈입니다.  
이러한 라이브러리 모듈은 독립적으로 실행되는 애플리케이션이 아니라, 다른 모듈에 종속성(dependency)으로 포함되어 빌드 시 .jar 파일 형태로 패키징됩니다.
- 빌드 과정: chat-api를 빌드하면, build.gradle 설정에 따라 <mark>**chat-core 모듈이 먼저 컴파일**</mark>되고, <mark>**그 결과물인 chat-core.jar 파일이 chat-api의 라이브러리로 포함**</mark>됩니다.
- 도커 이미지 생성: chat-api의 Dockerfile은 이렇게 chat-core.jar가 포함된 chat-api.jar 파일을 이미지 안으로 복사하여 실행 가능한 애플리케이션 이미지를 만듭니다.

따라서 chat-core는 스스로 실행되지 않기 때문에 Dockerfile이 필요 없습니다. 이는 멀티모듈 프로젝트에서 매우 일반적인 구조입니다.