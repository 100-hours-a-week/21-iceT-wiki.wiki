## 1. 개요 (Overview)

본 문서는 **AWS EC2 인스턴스** 위에 구축된 기존 **Docker 기반 3티어 아키텍처**(Dev/Prod 환경 분리)를 **Kubeadm을 활용한 <br>Kubernetes 멀티 노드 클러스터**로 확장하기 위한 **설정 명세서**입니다. <br> 개발 환경과 운영 환경을 명확히 분리하고, 지속적인 배포 자동화, 가용성 확보, 리소스 탄력성 강화를 목표로 클러스터를 설계합니다.

- **목적**: Dev/Prod 환경을 구분한 K8s 클러스터 기반으로 인프라의 **안정성**, **확장성**, **무중단 배포** 구조 확보
- **기존 구성**: Docker 기반 EC2 3티어 아키텍처 (Frontend - Backend - MySQL), CodeDeploy 활용
- **확장 방향**:
    - EC2 위 Kubeadm으로 Kubernetes 클러스터 구성 (Master + Worker)
    - CI/CD: 기존 GitHub + CodeDeploy → ArgoCD 기반 GitOps
    - DB는 Kubernetes 외부(EC2 MySQL)로 분리 유지


## **Kubeadm 도입 필요성 평가**

### **1. 현재 서비스 구조 및 한계**

현재 운영 중인 서비스는 AWS EC2 인스턴스 위에 구축된 **Docker 기반 3티어 아키텍처**(Frontend - Backend - MySQL)로 구성되어 있으며, **Dev, Stage, Prod 환경을 분리**하여 각각 독립된 VPC와 EC2 인프라 상에서 운영되고 있습니다. 각 계층은 Docker Compose 방식으로 구성되어 있으며, 배포 자동화는 **GitHub Actions**를 통해 진행하고 있습니다.

이와 같은 아키텍처는 초기에는 단순하고 직관적인 방식이지만, 다음과 같은 **확장성과 운영 측면의 한계가 나타납니다.** 이를 다음과 같은 방식으로 확장을 고려할 수 있습니다.

- **수직 확장(Scale-up)**: EC2 인스턴스의 사양을 높임 (t3.small → t3.large)
- **수평 확장(Scale-out)**: EC2 인스턴스 수를 늘리고 로드 밸런서를 붙여 분산 처리

이러한 방식은 단기적으로는 유효하지만, 아래와 같은 **구조적 한계**를 가지고 있습니다:

- **EC2 인스턴스별로 독립적인 Docker 컨테이너를 중앙 관리**가 필요
- 서비스 상태를 감시 불가하기에 웹 UI/CLI로 운영을 하며 배포 상태 모니터링 필요 및 롤백 가능
- Dev/Prod 환경 간 **배포 구성 및 자원 정책을 일관되게 관리하기 어려움 →** Helm values, Kustomize로Dev/Prod 환경에 같은 구조를 적용