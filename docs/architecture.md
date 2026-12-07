# 참조 아키텍처 도식

아래는 DNS, 정적 콘텐츠 배포, 가용 영역의 웹 서버 및 RDS 동기 복제 구조를 나타낸 참조 아키텍처다.

```mermaid
flowchart LR
    U[사용자]
    R53[Route 53]
    CF[CloudFront]
    S3[(S3 버킷)]

    U -->|DNS 조회| R53
    U -->|정적 콘텐츠 요청| CF
    CF -->|정적 파일 조회| S3

    subgraph VPC[VPC]
        direction LR
        subgraph PUB[퍼블릭 서브넷]
            ALB[ALB]
        end
        subgraph PRIV[프라이빗 서브넷]
            direction TB
            A[EC2 웹 서버 A]
            B[EC2 웹 서버 B]
        end
        subgraph DBNET[데이터베이스 서브넷]
            direction TB
            PRIMARY[(RDS 주 DB)]
            STANDBY[(RDS 대기 DB)]
        end
    end

    U -->|HTTPS 요청| ALB
    ALB -->|HTTPS 요청 분산| A
    ALB -->|HTTPS 요청 분산| B
    A -->|읽기·쓰기| PRIMARY
    B -->|읽기·쓰기| PRIMARY
    PRIMARY -.->|동기 복제| STANDBY
```
