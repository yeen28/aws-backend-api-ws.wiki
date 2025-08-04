multipass에 DynamoDB를 띄우고 테스트를 하려는데 이미지를 pull할 때, 다음과 같은 오류가 발생했습니다.

```bash
root@master:/home/ubuntu# docker pull amazon/dynamodb-local
Using default tag: latest
latest: Pulling from amazon/dynamodb-local
0e455f237a70: Retrying in 1 second
86dfa3aa60c0: Retrying in 1 second
4f4fb700ef54: Retrying in 1 second
eb9c849786d1: Waiting
error pulling image configuration: download failed after attempts=6: tls: failed to verify certificate: x509: certificate has expired or is not yet valid: current time 2025-06-28T04:36:54+09:00 is before 2025-07-21T04:42:23Z
```

> 해결방법 참고: https://blackholecoding.tistory.com/entry/Docker-ERROR-x509-certificate-has-expired-or-is-not-yet-valid-current-time

- 현재 날짜 시각은 8월 2일인데 3월에 찍어둔 스냅샷을 복원시켜 사용하려고 하니 인증서 만료 또는 시간 오류가 발생합니다.
```bash
ubuntu@master:~$ date
Tue Mar  5 06:47:21 KST 2025
```

## 시간 동기화 시키기 - 현재 시스템 시각을 업데이트 합니다.
For Ubuntu/Debian
```bash
sudo apt update
sudo apt install -y ntpdate
sudo ntpdate -s time.nist.gov
```

For CentOS/RHEL
```bash
sudo yum install -y ntp
sudo ntpdate -u time.nist.gov
```

## docker daemon 재시작
```bash
$ sudo systemctl restart docker
$ sudo systemctl status docker
```

## 해결 완료!
```bash
root@master:/etc/kubernetes# docker pull amazon/dynamodb-local
Using default tag: latest
latest: Pulling from amazon/dynamodb-local
0e455f237a70: Pull complete
86dfa3aa60c0: Pull complete
4f4fb700ef54: Pull complete
eb9c849786d1: Pull complete
Digest: sha256:2fed5e3a965a4ba5aa6ac82baec57058b5a3848e959d705518f3fd579a77e76b
Status: Downloaded newer image for amazon/dynamodb-local:latest
docker.io/amazon/dynamodb-local:latest
root@master:/etc/kubernetes# docker run -p 8000:8000 amazon/dynamodb-local -jar DynamoDBLocal.jar -inMemory -sharedDb
Initializing DynamoDB Local with the following configuration:
Port:	8000
InMemory:	true
Version:	3.0.0
DbPath:	null
SharedDb:	true
shouldDelayTransientStatuses:	false
CorsParams:	null

```