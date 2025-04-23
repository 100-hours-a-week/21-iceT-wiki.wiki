<a name="top"></a>

**Cloud WHY? 문서**

**개요**

> Koco 서비스의 클라우드 설계, 개발 중 사용한 기술들, 선택들에 대한 "왜?" 를 정리하는 문서입니다.
> 

## **목차**

> 설계
> 
> - [왜 클라우드 환경을 사용하나요?](https://github.com/100-hours-a-week/21-iceT-wiki/wiki/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-WHY%3F-%EB%AC%B8%EC%84%9C/_edit#cloud)
> - [왜 AWS + GCP 멀티클라우드를 도입했나요?](https://github.com/100-hours-a-week/21-iceT-wiki/wiki/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-WHY%3F-%EB%AC%B8%EC%84%9C/_edit#multi-cloud)
> - [왜 테라폼을 도입했나요?](https://github.com/100-hours-a-week/21-iceT-wiki/wiki/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-WHY%3F-%EB%AC%B8%EC%84%9C/_edit#terraform)
> - [왜 VPC를 사용하나요?](https://github.com/100-hours-a-week/21-iceT-wiki/wiki/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-WHY%3F-%EB%AC%B8%EC%84%9C/_edit#vpc)
> - [왜 GCP 에서는 VPC를 여러 개 생성하지 않나요?](https://github.com/100-hours-a-week/21-iceT-wiki/wiki/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-WHY%3F-%EB%AC%B8%EC%84%9C/_edit#gcp-vpc)
> - [왜 도메인 기반 라우팅을 사용하나요?](https://github.com/100-hours-a-week/21-iceT-wiki/wiki/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-WHY%3F-%EB%AC%B8%EC%84%9C/_edit#domain-routing)
> - [왜 VPN을 사용하나요?](https://github.com/100-hours-a-week/21-iceT-wiki/wiki/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-WHY%3F-%EB%AC%B8%EC%84%9C/_edit#vpn)
> - [왜 그 VPN을 사용했나요?](https://github.com/100-hours-a-week/21-iceT-wiki/wiki/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-WHY%3F-%EB%AC%B8%EC%84%9C/_edit#vpn-choice)
> 
> 빅뱅 배포
> 
> - [왜 빅뱅 배포 과정이 필요한가요?](https://github.com/100-hours-a-week/21-iceT-wiki/wiki/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-WHY%3F-%EB%AC%B8%EC%84%9C/_edit#bigbang)
> - [왜 Nginx를 사용하나요?](https://github.com/100-hours-a-week/21-iceT-wiki/wiki/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-WHY%3F-%EB%AC%B8%EC%84%9C/_edit#nginx)
> - [왜 MySQL을 사용하나요?](https://github.com/100-hours-a-week/21-iceT-wiki/wiki/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-WHY%3F-%EB%AC%B8%EC%84%9C/_edit#mysql)
> 
> CI
> 
> - [왜 CI 과정이 필요한가요?](https://github.com/100-hours-a-week/21-iceT-wiki/wiki/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-WHY%3F-%EB%AC%B8%EC%84%9C/_edit#ci)
> - [왜 브랜치 전략을 그렇게 수립했나요?](https://github.com/100-hours-a-week/21-iceT-wiki/wiki/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-WHY%3F-%EB%AC%B8%EC%84%9C/_edit#branch)
> 
> CD
> 
> - [왜 CD 과정이 필요한가요?](https://github.com/100-hours-a-week/21-iceT-wiki/wiki/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-WHY%3F-%EB%AC%B8%EC%84%9C/_edit#cd)
> - [왜 CloudFront를 도입했나요?](https://github.com/100-hours-a-week/21-iceT-wiki/wiki/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-WHY%3F-%EB%AC%B8%EC%84%9C/_edit#cloudfront)
> - [왜 이 dev 구조인가요?](https://github.com/100-hours-a-week/21-iceT-wiki/wiki/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-WHY%3F-%EB%AC%B8%EC%84%9C/_edit#dev-arch)
> - [왜 이 prod 구조인가요?](https://github.com/100-hours-a-week/21-iceT-wiki/wiki/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-WHY%3F-%EB%AC%B8%EC%84%9C/_edit#prod-arch)
> - [왜 그렇게 아키텍처를 구축했나요?](https://github.com/100-hours-a-week/21-iceT-wiki/wiki/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-WHY%3F-%EB%AC%B8%EC%84%9C/_edit#infra-arch)
> 
> Docker
> 
> - [왜 Docker를 도입했나요?](https://github.com/100-hours-a-week/21-iceT-wiki/wiki/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-WHY%3F-%EB%AC%B8%EC%84%9C/_edit#docker)
> - [왜 docker-compose를 사용했나요?](https://github.com/100-hours-a-week/21-iceT-wiki/wiki/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-WHY%3F-%EB%AC%B8%EC%84%9C/_edit#docker-compose)
> - [왜 secret-manager를 사용하나요?](https://github.com/100-hours-a-week/21-iceT-wiki/wiki/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-WHY%3F-%EB%AC%B8%EC%84%9C/_edit#secret-manager)
> - [왜 prod에서 HTTPS LB와 Nginx를 동시에 사용하나요?](https://github.com/100-hours-a-week/21-iceT-wiki/wiki/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-WHY%3F-%EB%AC%B8%EC%84%9C/_edit#https-nginx)
> 
> Kubeadm
> 
> - [왜 Kubeadm을 사용하나요?](https://github.com/100-hours-a-week/21-iceT-wiki/wiki/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-WHY%3F-%EB%AC%B8%EC%84%9C/_edit#kubeadm)
> - [왜 dev 클러스터 인프라 관점 아키텍처를 저렇게 구성했나요?](https://github.com/100-hours-a-week/21-iceT-wiki/wiki/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-WHY%3F-%EB%AC%B8%EC%84%9C/_edit#kubeadm-dev)
> - [왜 prod 클러스터 인프라 관점 아키텍처를 저렇게 구성했나요?](https://github.com/100-hours-a-week/21-iceT-wiki/wiki/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-WHY%3F-%EB%AC%B8%EC%84%9C/_edit#kubeadm-prod)

<a name="cloud"></a>

## ☁️ 왜 클라우드 환경을 사용하나요?

서비스 초기에는 직접 물리 서버를 구성하거나 남는 자원을 활용해 운영하는 것도 하나의 선택지였습니다.

우리 팀 역시 프로젝트 초기에 수작업 빌드와 배포를 반복하며 클라우드의 필요성에 대해 고민했습니다.

### 1. 예측 불가능한 상황에 유연하게 대응

- 트래픽 급증, AI 추론 요청 집중 등 변수에 대응하기 위해 빠른 확장 필요
- 온프레미스 대비 **인프라 확장/수정이 유연**

### 2. 자율적인 인프라 제어가 어려운 외부 환경

- 외부 VPS/지인 서버는 보안, 리소스, 네트워크 설정에 제약
- **GPU 활용 및 권한 제어가 필요한 AI 처리에 부적합**

### 3. 비용 효율적

- AWS 부트캠프 크레딧(약 100만 원) + GCP 무료 크레딧(약 43만 원)
- **물리 서버보다 실험 친화적이고 저렴**

[🔝 Top](https://github.com/100-hours-a-week/21-iceT-wiki/wiki/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-WHY%3F-%EB%AC%B8%EC%84%9C/_edit#top)