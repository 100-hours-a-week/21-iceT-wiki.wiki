## 개요 (Overview)

본 문서는 **AWS EC2 인스턴스** 위에 구축된 기존 **Docker 기반 3티어 아키텍처**(Dev/Prod 환경 분리)를 **Kubeadm을 활용한 <br>Kubernetes 멀티 노드 클러스터**로 확장하기 위한 **설정 명세서**입니다. <br> 개발 환경과 운영 환경을 명확히 분리하고, 지속적인 배포 자동화, 가용성 확보, 리소스 탄력성 강화를 목표로 클러스터를 설계합니다.

- **목적**: Dev/Prod 환경을 구분한 K8s 클러스터 기반으로 인프라의 **안정성**, **확장성**, **무중단 배포** 구조 확보
- **기존 구성**: Docker 기반 EC2 3티어 아키텍처 (Frontend - Backend - MySQL), CodeDeploy 활용
- **확장 방향**:
    - EC2 위 Kubeadm으로 Kubernetes 클러스터 구성 (Master + Worker)
    - CI/CD: 기존 GitHub + CodeDeploy → ArgoCD 기반 GitOps
    - DB는 Kubernetes 외부(EC2 MySQL)로 분리 유지

## 아키텍쳐
<img width="696" alt="image" src="https://github.com/user-attachments/assets/e7846e99-ae63-4ca8-a44e-ab42a1e8aa6e" />
<img width="256" alt="image" src="https://github.com/user-attachments/assets/3c1c2d9b-b972-4ff4-b0f7-e56512a5f941" />

![image](https://github.com/user-attachments/assets/4af4bf24-3d51-4652-8667-944f6229b328)


## **Kubeadm 도입 필요성 평가**

### **1. 현재 서비스 구조 및 한계**

현재 운영 중인 서비스는 AWS EC2 인스턴스 위에 구축된 **Docker 기반 3티어 아키텍처**(Frontend - Backend - MySQL)로 구성되어 있으며, **Dev, Stage, Prod 환경을 분리**하여 각각 독립된 VPC와 EC2 인프라 상에서 운영되고 있습니다. 각 계층은 Docker Compose 방식으로 구성되어 있으며, 배포 자동화는 **GitHub Actions**를 통해 진행하고 있습니다.

이와 같은 아키텍처는 초기에는 단순하고 직관적인 방식이지만, 다음과 같은 **확장성과 운영 측면의 한계가 나타납니다.** 이를 다음과 같은 방식으로 확장을 고려할 수 있습니다.

- **수직 확장(Scale-up)**: EC2 인스턴스의 사양을 높임 (t3.small → t3.large)
- **수평 확장(Scale-out)**: EC2 인스턴스 수를 늘리고 로드 밸런서를 붙여 분산 처리

이러한 방식은 단기적으로는 유효하지만, 아래와 같은 **구조적 한계**를 가지고 있습니다:

- **EC2 인스턴스별로 독립적인 Docker 컨테이너를 중앙 관리**가 필요
- 서비스 상태를 감시 불가하기에 웹 UI/CLI로 운영을 하며 배포 상태 모니터링 필요 및 롤백 가능
- Dev/Prod 환경 간 **배포 구성 및 자원 정책을 일관되게 관리하기 어려움 →** Helm values, Kustomize로 Dev/Prod 환경에 같은 구조를 적용
- 서비스의 무중단 배포 필요

### 2. kubeadm 도입 필요성

kubeadm을 통한 Kubernetes 클러스터 도입은 위 문제를 다음과 같이 해결할 수 있습니다.

- **다수 노드 통합 관리**: Master Node를 통한 중앙 집중형 클러스터 관리
- **자원 최적화 및 오토스케일링**: HPA(수평 오토스케일링)와 리소스 기반 스케줄링으로 트래픽 증감 대응
- **무중단 배포(Zero Downtime Deployment)**: Deployment 오브젝트를 통한 롤링 업데이트 및 버전 관리
- **서비스 복구 및 셀프 힐링(Self-healing)**: 노드 장애 및 파드 장애 발생 시 자동 복구
- **일관된 배포 환경**: Helm Chart, Kustomize 등을 통한 Dev/Stage/Prod 환경 구성 표준화
- **네이티브 모니터링/로깅**: Prometheus, Grafana, Fluent Bit 등과 연계하여 상태 감시 및 트러블슈팅 체계 구축

또한 kubeadm은 클라우드 벤더에 종속되지 않고, **직접 Kubernetes 표준 클러스터를 설치하고 제어**할 수 있어 서비스 확장성 및 인프라 독립성을 동시에 확보할 수 있습니다.


구분 | Deployment | DaemonSet | HPA
-- | -- | -- | --
목적 | 앱 배포/관리 | 노드마다 1개 필수 파드 배포 | 파드 수 자동 스케일링
대상 | 서비스 앱 (Next.js, Spring 등) | 시스템 에이전트 (Fluent Bit 등) | Deployment 리소스 감시
스케일링 방식 | 수동 설정 (replicas) | 노드 수만큼 고정 | 트래픽 기반 자동 조정
파드 수 | 내가 정함 (또는 HPA가 조정) | 노드 수와 같음 | HPA가 자동 조정


## Kubeadm 클러스터 설계
<h3>1. 클러스터 아키텍처 구성</h3>
<ul>
<li><strong>Master Node (Control Plane)</strong>
<ul>
<li>kube-apiserver</li>
<li>kube-controller-manager</li>
<li>kube-scheduler</li>
<li>etcd</li>
</ul>
</li>
<li><strong>Worker Node</strong>
<ul>
<li>kubelet</li>
<li>kube-proxy</li>
<li>containerd (컨테이너 런타임)</li>
<li>서비스 파드 (Next.js, Spring Boot)</li>
<li>모니터링 파드 (Prometheus, Grafana, Loki)</li>
<li>로깅 파드 (Fluent Bit)</li>
</ul>
</li>
</ul>
<h3>2. 노드 간 통신방식 및 네트워크</h3>
<ul>
<li><strong>CNI 플러그인</strong>: Calico (Pod 간 통신 및 네트워크 정책 관리)</li>
<li><strong>LoadBalancer</strong>: MetalLB를 통한 온프레미스 환경 내 로드밸런서 구성</li>
<li><strong>Service 타입</strong>: LoadBalancer, ClusterIP 혼합 사용</li>
</ul>
<h3>3. 서비스 컨테이너 배포 단위</h3>
<ul>
<li><strong>Deployment</strong>
<ul>
<li>Next.js, Spring Boot, Prometheus, Grafana, Loki를 각각 Deployment로 배포</li>
<li>기본 Replica 수 2개 (Next.js, Spring Boot), 모니터링 계열은 1개</li>
</ul>
</li>
<li><strong>DaemonSet</strong>
<ul>
<li>Fluent Bit을 DaemonSet으로 배포하여 모든 노드에 1개씩 설치</li>
</ul>
</li>
<li><strong>GitOps (ArgoCD)</strong>
<ul>
<li>모든 서비스는 Git 저장소를 기준으로 선언형(Declarative)으로 관리</li>
<li>ArgoCD를 통해 클러스터 상태를 Git 저장소 상태와 동기화</li>
</ul>
</li>
</ul>
<h3>4. 스케일링 전략</h3>
<ul>
<li><strong>Horizontal Pod Autoscaler(HPA)</strong> 적용
<ul>
<li>CPU 사용률 50% 이상 초과 시 Pod 추가 생성</li>
<li>Metrics Server를 통해 실시간 리소스 사용량 수집</li>
</ul>
</li>
<li><strong>Deployment 설정</strong>
<ul>
<li>Rolling Update 방식으로 무중단 배포</li>
<li>설정 예시: maxSurge=1, maxUnavailable=1</li>
</ul>
</li>
</ul>
<h3>5. 장애 대응 및 운영 전략</h3>
<ul>
<li><strong>Self-healing</strong>
<ul>
<li>파드 장애 발생 시 ReplicaSet이 자동으로 새로운 파드를 생성하여 복구</li>
</ul>
</li>
<li><strong>노드 장애 대응</strong>
<ul>
<li>노드 장애 발생 시 스케줄러가 다른 노드에 파드를 재배치</li>
</ul>
</li>
<li><strong>모니터링 및 로깅</strong>
<ul>
<li>Prometheus로 메트릭 수집</li>
<li>Grafana로 대시보드 구성</li>
<li>Loki+Fluent Bit으로 로그 수집 및 중앙 집중화</li>
</ul>
</li>
</ul>
<h3>6. 기존 Docker Compose 배포 고도화</h3>
<ul>
<li><strong>Helm Chart</strong>
<ul>
<li>기존 Docker Compose 기반 서비스를 Helm Chart로 변환하여 패키징</li>
<li>환경 별(Dev/Stage/Prod)로 values.yaml을 분리하여 일관성 확보</li>
</ul>
</li>
<li><strong>Kustomize</strong>
<ul>
<li>환경 별 오버레이 관리(예: dev, prod 설정 분리)</li>
</ul>
</li>
</ul>
<h3>7. 기타 주요 설정</h3>

항목 | 내용
-- | --
Kubernetes 버전 | 1.29.x
클러스터 네트워크 범위 | 192.168.0.0/16
Pod CIDR 설정 | --pod-network-cidr=192.168.0.0/16
API Server 포트 | 6443
MetalLB Address Pool | 192.168.1.240-192.168.1.250
Fluent Bit | DaemonSet 배포 (모든 노드 적용)


<!-- notionvc: 996d410d-99e6-426f-be74-cfc947233b41 -->