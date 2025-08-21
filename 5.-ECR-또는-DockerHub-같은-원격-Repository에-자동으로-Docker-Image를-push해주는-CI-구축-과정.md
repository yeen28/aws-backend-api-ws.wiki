# ECR에 자동으로 이미지 생성해주는 CI 구축 과정

## workflow 구조
workflow: 한 개 이상의 job을 실행할 수 있는 자동화된 작업

```
name:  # workflow의 이름
on:  # 해당 workflow를 실행시키는 event(trigger)와 branch 정의
jobs:  # 자동으로 수행할 작업들. 한 가지 runner 안에서 실행되는 여러 가지 step들의 모음.
  steps:  # 순서에 따라 실행되며 step끼리 데이터들을 공유 가능
```
- 각각의 step들은 일종의 shell script처럼 실행됩니다.
- job은 다른 job에 의존관계를 가질 수 있고, 병렬 실행도 가능합니다.

#### 예시
레포지토리의 최신 코드를 복사해와서 Gradle build를 수행하는 코드
```
name: Java CI with Gradle PR Test			# workflow의 이름 

on:
  pull_request:						# workflow를 실행시키는 이벤트(트리거)
    branches: [ "develop", "master" ]			# 적용 브랜치 

jobs:
  test:							# job 이름 
    runs-on: ubuntu-latest				# run 할 운영체제 
    steps:
      - name: Checkout					# step 이름
        uses: actions/checkout@v3			# 리포지토리의 최신 소스 코드를 workflow의 작업 디렉토리로 복사
  
      - name: Set up JDK 11
        uses: actions/setup-java@v3 			# java 버전 설정 
        with:
          distribution: 'temurin'
          java-version: '11'
 
      - name: Cache Gradle packages
        uses: actions/cache@v2				# Gradle dependency 캐싱 설정(테스트 속도 향상)
        with:
          path: |
            ~/.gradle/caches
            ~/.gradle/wrapper
          key: ${{ runner.os }}-gradle-${{ hashFiles('**/*.gradle*', '**/gradle-wrapper.properties') }}
          restore-keys: |
            ${{ runner.os }}-gradle-
            
      - name: Grant execute permission for gradlew
        run: chmod +x gradlew				# Gradle wrapper 파일 실행 권한 부여
        
      - name: Build with Gradle
        run: ./gradlew build				# Gradle build를 수행
```

## Secrets로 env.yaml(환경변수가 담긴 파일) 파일 생성
Github에 올리지 못하는 Secret key 정보가 있고 env.yaml 파일에서 환경 변수로 관리한다면 Actions 실행 시 빌드 오류가 발생할 수 있습니다.

이를 해결하기 위해 Secrets를 활용하여 Actions 실행 시에만 env.yaml 파일의 내용이 채워지도록 설정해주어야 합니다.


---

# DockerHub에 Image Push하기

https://github.com/yeen28/aws-backend-api-ws/blob/release-v0.1/.github/workflows/ci-and-image-push.yml

GitHub에 Commit을 수행하면 GitHub Action에서 자동으로 Gradle Build가 진행되고 Docker Image를 만든 뒤 DockerHub에 push합니다.  
DockerHub의 username과 token은 Github의 Secret에 등록하여 보안을 유지합니다.

![image](image/img-01.png)

Github Action에서 Docker Image를 push한 뒤 DockerHub에 Image가 정상적으로 업로드된 것을 확인할 수 있습니다.  
![image](image/img-02.png)