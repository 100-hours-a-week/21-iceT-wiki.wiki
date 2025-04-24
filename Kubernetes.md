# Kubernetes 아키텍처 다이어그램
Kubernetes 클러스터에서 서비스가 구성된 전반적인 구조 그림. (예: 클러스터 노드 배치, 각 파드가 어떤 노드에 있고 어떤 서비스로 묶여있는지, 외부 요청이 Ingress를 통해 들어와 파드로 전달되는 경로 등)

<br>

# 설계 설명 및 타당성 보고서
왜 Kubernetes를 도입하기로 했는지 서비스 맥락에서 충분히 설명한 문서. 여기에는 Kubeadm **대비 추가로 충족해야 할 요구사항**과 Kubernetes로 그것을 해결하는 방식이 포함됩니다. (예: 고급 배포전략 필요 -> Kubernetes의 Rolling Update 및 **Canary** 구현으로 대응) 또한 Kubernetes 리소스 선택과 구성에 대한 설명(Deployment vs StatefulSet 사용 이유 등)을 담아 **설계상의 의사결정 근거**를 명확히 합니다.

<br>

# Kubernetes 리소스 명세서
서비스 배포에 사용되는 주요 Kubernetes 리소스들의 설정 값을 표 또는 목록으로 제시합니다. (예: 각 Deployment의 이름, Replica 개수, 컨테이너 자원 할당(CPU/메모리), 사용 이미지, 적용된 HPA(Horizontal Pod Autoscaler) 설정, ConfigMap/Secret 항목 등) 또한 클러스터 구성에 특이사항이 있다면 (예: Node 간 스케줄링 제한, Taint/Toleration, 네트워크 정책) 함께 기술합니다. 가능하다면 부분적인 **YAML 매니페스트 예시**를 포함하여, 실제 구현에 가깝게 표현합니다.

<br>

# 추가 자료(선택)
Kubernetes 환경에서의 배포 시나리오를 보여주는 **예시**를 포함할 수 있습니다. (예: 신규 버전 배포 시 Rolling Update가 진행되는 순서를 도식화, 실패 시 **Helm** Rollback 예시, Kubernetes Dashboard나 kubectl 출력 예시 등) 이러한 자료를 통해 Kubernetes 도입의 효과와 운영 과정을 더욱 명확히 전달하십시오.