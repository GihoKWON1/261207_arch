# Kubernetes 기반 참조 아키텍처 도식

Amazon EKS를 이용해 애플리케이션 컨테이너를 운영하는 구성을 나타낸다. EKS 컨트롤 플레인은 AWS 관리 영역에 두고, 워커 노드는 VPC 내 프라이빗 서브넷의 여러 가용 영역에 배치한다. 인터넷 트래픽은 퍼블릭 서브넷의 ALB에서 수신하고, AWS Load Balancer Controller가 관리하는 Ingress 규칙을 통해 Kubernetes Service와 애플리케이션 Pod로 전달한다.

정적 파일은 CloudFront와 S3로 별도 제공하며, 애플리케이션 데이터는 프라이빗 데이터베이스 서브넷의 RDS Multi-AZ 구성에 저장한다.

```mermaid
flowchart LR
    U[사용자]
    R53[Route 53]
    CF[CloudFront]
    S3[(S3 버킷<br/>정적 파일)]
    EKSCP[EKS 관리형 컨트롤 플레인]

    U -->|DNS 조회| R53
    U -->|정적 콘텐츠 요청| CF
    CF -->|정적 파일 조회| S3

    subgraph VPC[VPC]
        direction LR
        subgraph PUB[퍼블릭 서브넷 - 복수 가용 영역]
            ALB[Application Load Balancer]
        end

        subgraph PRIV[프라이빗 서브넷 - 복수 가용 영역]
            direction TB
            subgraph EKS[EKS 데이터 플레인]
                direction TB
                LBC[AWS Load Balancer Controller]
                subgraph NODES[관리형 노드 그룹]
                    direction LR
                    subgraph NODEA[워커 노드 A]
                        PODA1[애플리케이션 Pod A-1]
                        PODA2[애플리케이션 Pod A-2]
                    end
                    subgraph NODEB[워커 노드 B]
                        PODB1[애플리케이션 Pod B-1]
                        PODB2[애플리케이션 Pod B-2]
                    end
                end
                SVC[Kubernetes Service]
                ING[Kubernetes Ingress]
            end
        end

        subgraph DBNET[프라이빗 데이터베이스 서브넷]
            direction TB
            PRIMARY[(RDS 주 DB)]
            STANDBY[(RDS 대기 DB)]
        end
    end

    EKSCP -.->|클러스터 제어·상태 관리| EKS
    LBC -->|Ingress 감시 및 ALB 구성| ING
    U -->|HTTPS 요청| ALB
    ALB -->|Ingress 규칙에 따라 전달| ING
    ING -->|서비스 라우팅| SVC
    SVC -->|Pod 부하 분산| PODA1
    SVC -->|Pod 부하 분산| PODA2
    SVC -->|Pod 부하 분산| PODB1
    SVC -->|Pod 부하 분산| PODB2
    PODA1 -->|읽기·쓰기| PRIMARY
    PODA2 -->|읽기·쓰기| PRIMARY
    PODB1 -->|읽기·쓰기| PRIMARY
    PODB2 -->|읽기·쓰기| PRIMARY
    PRIMARY -.->|Multi-AZ 동기 복제| STANDBY
```

## 구성 요소와 역할

- **Amazon EKS 컨트롤 플레인**: Kubernetes API 서버와 클러스터 제어 기능을 AWS가 관리한다.
- **관리형 노드 그룹**: 프라이빗 서브넷의 복수 가용 영역에 워커 노드를 배치한다. 각 노드에서 애플리케이션 Pod를 실행한다.
- **AWS Load Balancer Controller / Ingress**: Kubernetes Ingress 리소스를 감시하고 ALB 및 라우팅 규칙을 구성한다.
- **Kubernetes Service**: Pod 집합에 안정적인 접근 지점을 제공하고 요청을 Pod로 분산한다.
- **CloudFront / S3**: 정적 콘텐츠를 애플리케이션 트래픽과 분리해 배포한다. 실제 운영에서는 S3 버킷을 비공개로 두고 CloudFront Origin Access Control(OAC)을 적용하는 구성을 권장한다.
- **Amazon RDS Multi-AZ**: 애플리케이션 Pod는 주 DB에 연결하며, 대기 DB로의 동기 복제와 장애 조치는 RDS가 관리한다.

## 설계상 유의사항

- ALB는 일반적으로 퍼블릭 서브넷에, EKS 워커 노드는 프라이빗 서브넷에 배치한다.
- EKS 컨트롤 플레인은 AWS 관리형 영역에 존재하므로 VPC 내부의 EC2 서버처럼 배치한 것으로 이해해서는 안 된다. 도식의 점선은 컨트롤 플레인과 데이터 플레인 사이의 논리적 제어 관계를 나타낸다.
- Pod의 개수와 노드 수는 실제 서비스 부하에 따라 조정한다. 운영 환경에서는 Horizontal Pod Autoscaler와 Cluster Autoscaler 또는 Karpenter를 함께 검토할 수 있다.
- RDS Multi-AZ 대기 인스턴스는 일반적인 읽기 확장용 복제본과 다르며, 애플리케이션이 대기 DB에 직접 읽기 요청을 분산하는 구조로 표현하지 않는다.
