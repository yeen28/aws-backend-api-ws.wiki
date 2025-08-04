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

