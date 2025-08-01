# 현재 구조
- user마다 가입할 수 있는 group이 있고 user:group은 1:N 입니다.
- AWS Cognito를 사용합니다.
- FE에서 Cognito로 user를 인증한 뒤 BE에서 user에 대한 DB처리 하는 것은 AWS Lambda로 처리합니다.  
  그리고 group CRUD는 EC2에서 처리합니다.
- 그래서 user에 대한 DB와 group에 대한 DB를 각각 구성합니다.  
  (즉, 2개의 table이 아닌 2개의 RDB를 사용)

<br/>

# 현재 구조에 대한 진단

> 다음 내용들은 Amazon Q를 사용했습니다.

## 현재 구조의 잠재적 문제점:
1. 사용자와 그룹 데이터가 서로 다른 RDB에 분리되어 있어 데이터 일관성 유지가 어려움
2. 사용자-그룹 간 관계 조회 시 cross-database 쿼리가 필요해 성능 저하 가능성
3. Lambda와 EC2로 서비스가 분리되어 있어 운영 복잡도 증가

## 개선된 설계 제안:
1. 데이터베이스 설계:
```sql
-- Users Table (Aurora MySQL)
CREATE TABLE users (
    id VARCHAR(36) PRIMARY KEY,  -- Cognito User ID
    email VARCHAR(255) UNIQUE NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Groups Table
CREATE TABLE groups (
    id VARCHAR(36) PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    description TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- User-Group Mapping Table
CREATE TABLE user_groups (
    user_id VARCHAR(36),
    group_id VARCHAR(36),
    role VARCHAR(20),  -- admin, member 등
    joined_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (user_id, group_id),
    FOREIGN KEY (user_id) REFERENCES users(id),
    FOREIGN KEY (group_id) REFERENCES groups(id)
);
```

2. 아키텍처 개선안:
- 단일 Aurora MySQL 클러스터 사용 (Multi-AZ 구성)
- 읽기 부하가 높은 경우를 위한 Read Replica 구성
- Application Layer는 ECS/EKS로 통합 구성
  - Lambda 대신 컨테이너 기반 마이크로서비스 아키텍처 채택
  - 사용자/그룹 관리를 별도 서비스로 분리하되 동일한 인프라에서 운영

3. 확장성 고려사항:
- 사용자-그룹 매핑 테이블에 파티셔닝 적용
- 자주 조회되는 데이터는 ElastiCache Redis로 캐싱
- 그룹 멤버십 조회를 위한 인덱스 최적화

4. 서비스 구성:
```
Cognito -> API Gateway -> ECS/EKS
                         ├── User Service
                         ├── Group Service
                         └── Membership Service
```

5. 데이터 일관성 유지:
- 트랜잭션이 필요한 작업은 단일 데이터베이스에서 처리
- 서비스 간 통신은 이벤트 기반 아키텍처 사용 (EventBridge)

6. 보안:
- Cognito 사용자 풀과 DB 사용자 매핑 관리
- IAM Role을 통한 세분화된 권한 관리
- VPC 내부 서비스 배치

이러한 설계는 다음과 같은 장점이 있습니다.
- 데이터 일관성 보장
- 확장성 확보
- 운영 복잡도 감소
- 비용 효율적인 리소스 활용
- 안정적인 트랜잭션 처리

대규모 서비스를 고려할 때 초기에는 이러한 단순화된 구조로 시작하고, 필요에 따라 서비스나 데이터베이스를 분리하는 것을 추천드립니다.

<br/>

# 대규모 데이터가 이미 존재하는 상황에서의 데이터베이스 분리 전략

## 1. 데이터베이스 분리 설계

```
1) User Database (Aurora MySQL)
- users
  - id (Cognito ID)
  - email
  - status
  - created_at
  - last_login

- user_metadata
  - user_id
  - metadata_key
  - metadata_value

2) Group Database (Aurora MySQL)
- groups
  - id
  - name
  - description
  - status
  - created_at

- group_memberships
  - id
  - group_id
  - user_id (Cognito ID)
  - role
  - joined_at
```

## 2. 데이터 동기화 및 일관성 유지 전략

```
EventBridge -> SNS -> SQS 구조로 이벤트 기반 동기화

[User Service]     [Group Service]
     │                   │
     └─── EventBridge ───┘
           │
     [SNS Topic]
      /         \
[SQS Queue]  [SQS Queue]
```

## 3. 서비스 아키텍처

```
Client -> CloudFront -> API Gateway
                          │
                          ├── Cognito (인증)
                          │
                          ├── Lambda (User Service)
                          │   └── User Database
                          │
                          └── ECS/EKS (Group Service)
                              └── Group Database
```

## 4. 데이터 분리 전략

a) 단계적 마이그레이션:
```
1단계: Read-Only 복제
- 기존 DB -> 새로운 DB로 실시간 복제
- 읽기 작업 점진적 전환

2단계: Write 분리
- 신규 쓰기 작업을 새 DB로 전환
- 이중 쓰기(Dual Write) 패턴 적용

3단계: 완전 분리
- 기존 데이터 정합성 검증
- 전체 트래픽 새 DB로 전환
```

b) 샤딩 전략:
```
Group Database:
- 그룹 ID 기반 샤딩
- 각 샤드는 독립적인 Aurora 클러스터

Membership 데이터:
- user_id 기반 샤딩
- 특정 사용자의 모든 그룹 멤버십이 동일 샤드에 위치
```

## 5. 성능 최적화:
```
1) 캐싱 계층:
- User Service: ElastiCache Redis
  - 사용자 프로필 캐싱
  - TTL: 15분

- Group Service: ElastiCache Redis
  - 그룹 정보 캐싱
  - 멤버십 정보 캐싱
  - TTL: 그룹(1시간), 멤버십(5분)

2) 읽기 성능:
- Aurora Read Replica 구성
- 리전별 복제본 배치

3) 쓰기 성능:
- 배치 처리 구현
- 비동기 처리 패턴 적용
```

## 6. 운영 고려사항:
```
모니터링:
- CloudWatch 메트릭 설정
  - 데이터베이스 부하
  - 서비스 레이턴시
  - 에러율

장애 대응:
- Circuit Breaker 패턴 구현
- Fallback 메커니즘 구현
- 데이터 복구 절차 수립
```

## 7. 데이터 정합성 보장:
```java
// 예시: 그룹 멤버십 변경 시
@Transactional
public void updateGroupMembership(String userId, String groupId, String role) {
    // 1. 멤버십 변경
    groupMembershipRepository.updateMembership(userId, groupId, role);
    
    // 2. 이벤트 발행
    EventBridge.publishEvent(MembershipChangedEvent.builder()
        .userId(userId)
        .groupId(groupId)
        .role(role)
        .timestamp(Instant.now())
        .build());
}
```

## 8. 확장성 고려사항:
- 데이터베이스 Auto Scaling 설정
- 서비스별 독립적인 스케일링 정책
- 리전간 데이터 복제 구성

이러한 분리 전략의 장점:
- 서비스별 독립적인 스케일링 가능
- 장애 영향도 격리
- 데이터 모델의 독립적 진화 가능
- 서비스별 최적화된 인프라 구성 가능

주의사항:
- 데이터 동기화 지연 고려
- 트랜잭션 처리 복잡도 증가
- 운영 복잡도 증가
- 비용 증가 가능성

이러한 구조로 전환 시 철저한 테스트와 모니터링이 필요하며, 점진적인 마이그레이션을 통해 리스크를 최소화하는 것이 중요합니다.