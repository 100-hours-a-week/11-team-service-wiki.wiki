## 목차

## 목차

- [1. 도입 배경](#1-도입-배경)
  - [1.1 서비스 배경](#11-서비스-배경)
  - [1.2 기존 아키텍처 개요](#12-기존-아키텍처-개요)
  - [1.3 기존 아키텍처의 한계점 및 쿠버네티스 도입을 통한 해결 방안](#13-기존-아키텍처의-한계점-및-쿠버네티스-도입을-통한-해결-방안)
  - [1.4 Kubeadm 선택 이유](#14-kubeadm-선택-이유)

- [2. 아키텍처 설계](#2-아키텍처-설계)
  - [2.1 설계 목표](#21-설계-목표)
  - [2.2 인프라 토폴로지 및 트래픽 흐름](#22-인프라-토폴로지-및-트래픽-흐름)
  - [2.3 Kubernetes 클러스터 네트워크 아키텍처](#23-kubernetes-클러스터-네트워크-아키텍처)
    - [2.3.1 Control Plane 구성](#231-control-plane-구성)
  - [2.4 Worker Node 설계](#24-worker-node-설계)
  - [2.5 서비스 배포 구조](#25-서비스-배포-구조)
  - [2.6 네트워크 구성 (CNI)](#26-네트워크-구성-cni)
  - [2.7 환경 분리 전략](#27-환경-분리-전략)
  - [2.8 노드 사이징](#28-노드-사이징)
    - [2.8.1 서비스 상황](#281-서비스-상황)
    - [2.8.2 CCU, 피크 RPS를 통한 최대 Replica 계산](#282-ccu-피크-rps를-통한-최대-replica-계산)
    - [2.8.3 Pod Request, Limit 결정](#283-pod-request-limit-결정)
    - [2.8.4 노드 사이징](#284-노드-사이징)
  - [2.9 HPA 및 Cluster Autoscaler](#29-hpa-및-cluster-autoscaler)
    - [2.9.1 Pod 단위 수평 확장(HPA)](#291-pod-단위-수평-확장hpa)
    - [2.9.2 Node 단위 확장(Cluster Autoscaler)](#292-node-단위-확장cluster-autoscaler)
  - [2.10 상태 저장 데이터 처리 전략](#210-상태-저장-데이터-처리-전략)
  - [2.11 클러스터 컴포넌트 정리](#211-클러스터-컴포넌트-정리)

- [3. 오케스트레이션(Deployment/ReplicaSet) 및 운영 전략](#3-오케스트레이션deploymentreplicaset-및-운영-전략)
  - [3.1 Deployment/ReplicaSet 기반 파드 확장](#31-deploymentreplicaset-기반-파드-확장)
  - [3.2 Deployment 기반 Rolling Update(무중단 배포)](#32-deployment-기반-rolling-update무중단-배포)
  - [3.3 Pod-affinity와 Pod Anti-affinity](#33-pod-affinity와-pod-anti-affinity)
  - [3.4 장애 시 재시작 정책 및 자가 치유(Self-healing)](#34-장애-시-재시작-정책-및-자가-치유self-healing)
  - [3.5 배포 도구](#35-배포-도구)
  - [3.6 모니터링 및 장애 알림](#36-모니터링-및-장애-알림)
  - [3.7 ConfigMap, Secret 명세](#37-configmap-secret-명세)

- [부록 A](#부록-a)
  - [A-1. 애플리케이션 워크로드 (namespace: app)](#a-1-애플리케이션-워크로드-namespace-app)
  - [A-2. 클러스터 필수 시스템 (namespace: kube-system)](#a-2-클러스터-필수-시스템-namespace-kube-system)
  - [A-3. 트래픽 (namespace: ingress-nginx or ingress)](#a-3-트래픽-namespace-ingress-nginx-or-ingress)
  - [A-4. 오토스케일 (namespace: kube-system or autoscaler)](#a-4-오토스케일-namespace-kube-system-or-autoscaler)
  - [A-5. 모니터링, 로깅 (namespace: monitoring, logging)](#a-5-모니터링-로깅-namespace-monitoring-logging)
  - [A-6. 스토리지 (namespace: openebs or kube-system) — 향후 도입](#a-6-스토리지-namespace-openebs-or-kube-system--향후-도입)

# 1. 도입 배경

## 1.1 서비스 배경

본 서비스는 V2 기준 MAU 100만 명의 유저가 사용하는 서비스로 채용 공고가 올라오는 시점에 스파이크형 트래픽이 몰리는 상황이 예상됩니다. 실시간 채팅 기능을 제공하기에 실시간 채팅 특성 사 장애 발생 시 사용자 간의 소통이 즉시 지연, 중단 돼 이용에 직접적인 불편함을 바로 느끼게 됩니다. 스파이크형 트래픽 발생에 따른 장애 발생에 대비하기 위해 빠른 수평확장이 이루어져야 합니다. 

- MAU 100만 명
- 채용 공고 업로드 시점에 스파이크형 트래픽 발생
- 끊김 없는 실시간 채팅 서비스 제공 필요

→ 스파이크형 트래픽에 대비하는 빠른 수평 확장 필요. 

## 1.2. 기존 아키텍처 개요
<img width="600" alt="V2_Infra drawio" src="https://github.com/user-attachments/assets/6d4cd7f1-9cbb-4712-8756-b755877e8dbf" />


### 1. 멀티 인스턴스

서비스 단위 수평확장을 고려하여 인스턴스별로 역할을 분리해 각 인스턴스에 하나의 서비스(웹/앱/AI)를 가동하도록 하였습니다.  

### 2. AutoScalingGroup 사용

인스턴스별 수평확장을 위해 AutoScalingGroup, AutoScalingGroup trigger를 적용해 헬스 체크 결과 unhealthy 판단 시 인스턴스 종료 및 새 인스턴스가 기동되도록 하였습니다. 

### 3. Terraform user_data 사용으로 인스턴스 가동 시 컨테이너 기동 자동화

AutoScalingGroup의 설정 하에 새로운 인스턴스 가동 시 적용될 launch template의 user_data 에 스크립트를 작성하여 컨테이너 기동에 필요한 docker compose 파일을 s3에서, 환경변수를 parameter store에서 가져오고 환경변수를 주입해 docker compose로 컨테이너를 실행하는 일련의 과정을 명시해 자동화하였습니다. 

## 1.3 기존 아키텍처의 한계점 및 쿠버네티스 도입을 통한 해결 방안

### 1. 수평 확장 소요 시간 단축

 기존 방식은 하나의 인스턴스에 한 서비스의 한 프로세스를 실행시킵니다. 이에 따라 ASG를 통한 수평 확장 시 인스턴스 단위로의 확장이 이루어져 수평 확장 시 EC2 부팅, user_data로 필요한 환경 변수와 파일 다운로드, 도커 이미지 pulll, 앱 기동까지 수 분이라는 시간이 소요됩니다. 

 하지만 쿠버네티스 도입 시 노드의 여유가 있다는 배경 아래 파드 단위로 수평확장이 이루어져 EC2 재기동 시간이 제외되어 몇 초에서 수십 초의 시간만 소요하게 됩니다.  

 또한 노드가 내려가더라도, 노드 위에 있던 Pod가 그즉시 다른 노드로 재스케줄된다는 점에서도 빠른 확장을 구현할 수 있습니다. 

 이는 스파이크형 트래픽 시 트래픽 분산 필요 시 빠른 수평확장을 이루어 안정성을 유지할 수 있도록 할 것입니다. 

### 2. 새 버전 배포 과정의 용이화

 버전 배포 시 BlueGreen 방식을 사용해 새 서버를 모두 띄워둔 뒤 엔드포인트를 변경하고, 기존 서버를 종료시키는 방법으로 진행하였으며, 이 과정에서 번거로움을 느꼈습니다.

 쿠버네티스는 이를 기능으로 제공해 Deployment가 롤링 업데이트를 진행해 수고로움을 덜 수 있다고 생각하며, 배포 과정에 있어서 발생할 수 있는 휴먼 에러를 제거할 수 있다고 생각합니다. 

### 3. YAML 파일 사용을 통한 디버깅 시간 감축

 인스턴스 재기동 자동화, 배포 자동화 과정에 있어 terraform user_data, SSM command 스크립트의 작성과 syntax error 디버깅에 많은 시간을 소요하였습니다. 

 쿠버네티스 도입 시 선언형 방식을 통한 인스턴스 기동 자동화와 yaml 파일 사용 작업 방식을 통해 디버깅 시간을 감축할 수 있을 거라 생각합니다. 

### 4. 헬스체크의 세밀화

 인스턴스의 상태는 AutoScalingGroup의 인스턴스 상태관리 탭을 통해 확인할 수 있었습니다. 하지만 ASG는 단순히 EC2가 부팅되고 OS가 정상이라면 새 서버가 기동되고 아직 트래픽을 받을 준비가 되지 않은 상태였을 때와 중지 중인 인스턴스에 대해서도 Healthy가 표시되어 인스턴스 접속을 통해서만 정확한 확인을 할 수 있다는 문제가 있었습니다. 

 또한 CD 파일 작성 과정에서도 중지 중인 인스턴스는 헬스체크의 대상에서 제외하는 라인의 코드를 추가적으로 작성해 줘야 하는 번거로움이 있었습니다. 

 쿠버네티스 도입 시 Service는 ReadinessProbe를 활용하여 Ready Pod만 엔드포인트로 등록하기에 위와 같은 문제가 해결될 것이라 생각합니다. 

### 5. 효율적인 자원 사용

```
EC2 (backend)
   ㄴcontainer backend

EC2 (ai)
   ㄴcontainer ai
```

 기존 방식은 인스턴스 별로 하나의 서비스를 가동시킵니다. 또한 인스턴스 단위의 로드밸런싱을 수행하며, 인스턴스 내 포트 충돌이 발생하지 않도록 하기 위해 인스턴스에 하나의 프로세스만을 실행하였습니다. 하지만 이는 해당 프로세스가 점유하는 자원 외의 자원은 유휴자원으로 남아있는다는 점에서 자원이 비효율적으로 사용되고 있음을 알 수 있습니다. 이는 가동하는 인스턴스 대수 감축에 따른 비용 절감으로 이어질 것이라 생각합니다. 

```
Node (EC2)
 ├ backend pod
 ├ backend pod
 ├ web pod
 ├ ai pod
 └ metrics pod
```

 쿠버네티스 도입 시 Pod 별로 network namespace를 가져 여러 pod가 같은 포트를 사용해도 IP가 달라 한 서버에 여러 pod를 올릴 수 있다는 점에서, 자원을 보다 효율적으로 사용할 수 있을 거라 생각합니다. 

## 1.4. Kubeadm 선택 이유

Managed Kubernetes인 EKS도 고려했지만 Kubernetes 구성 요소(Control Plane, CNI, etcd 등)를 직접 구성하고 클러스터 내부 동작을 깊이 이해하기 위해 kubeadm 기반으로 설계를 진행했습니다.

특히 학습 및 아키텍처 설계 관점에서 Control Plane 구성, 네트워크 플러그인, autoscaling 구조를 직접 설계하는 경험을 얻고자 했습니다.

# 2. 아키텍처 설계

## 2.1. 설계 목표

- **스파이크 트래픽 대응**: Pod 단위 수평 확장(HPA)으로 빠르게 처리량 확보
- **고가용성**: 멀티 AZ에 워커 노드를 분산 배치하고, 장애 시 Pod 재스케줄로 서비스 연속성 확보
- **운영 단순화/표준화**: Deployment/Service/Ingress/HPA 등 Kubernetes 오브젝트로 배포, 확장, 헬스체크를 선언형으로 통일
- **비용 최적화**: Node에 여러 Pod를 배치해 유휴 자원 감소

## 2.2. 인프라 토폴로지 및 트래픽 흐름


<img width="1498" alt="쿠버네티스2 drawio (3)" src="https://github.com/user-attachments/assets/0a2e87f9-01ee-4617-8728-e7453ef9db23" />


Kubernetes 클러스터는 기존 서비스의 네트워크 구조를 유지하면서 Kubernetes 워크로드를 배치하는 방식으로 설계하였습니다.

- **Public Subnet**
    - Internet-facing ALB
    - Egress Proxy Server
- **Private Subnet**
    - Kubernetes Control Plane 노드
    - Kubernetes Worker 노드
    - RDS 데이터베이스

외부 트래픽은 Internet-facing ALB를 통해서만 클러스터로 유입되며 트래픽 흐름은 다음과 같습니다. 

```
Internet -> ALB -> Ingress -> Service -> Pod
```

클러스터 내부 Pod 간 통신은 Kubernetes Service 및 NetworkPolicy를 통해 제어됩니다. 

```bash
Backend Pods -> ClusterIP DNS -> AI Service -> AI Pods
```

Private Subnet에 배치된 Kubernetes 노드들은 외부 네트워크로 직접 접근하지 않고, **egress proxy 서버를 통해서만 outbound 트래픽이 허용되는 구조**로 설계하였습니다. 이를 통해 외부 통신 경로를 단일화하고 보안 통제 및 네트워크 감사가 가능하도록 합니다.

```bash
Backend Pods -> Egress Proxy Server -> Internet
AI Pods -> Egress Proxy Server -> Internet
```

## 2.3. Kubernetes 클러스터 네트워크 아키텍처

### 2.3.1. Control Plane 구성

Kubernetes 클러스터는 kubeadm을 이용하여 구성합니다.

Control Plane 노드는 클러스터의 상태 관리 및 스케줄링을 담당하며 다음과 같은 구성 요소로 이루어집니다.

- kube-apiserver
- kube-scheduler
- kube-controller-manager
- etcd

프로덕션 환경에서의 안정성을 고려하여 Control Plane 노드는 **3대로 구성합니다.** etcd는 과반수 기반(quorum) 합의 알고리즘을 사용하기 때문에 3대 구성 시 1대의 장애가 발생하더라도 클러스터 운영을 지속할 수 있기 때문입니다. 

Control Plane 노드의 API endpoint를 안정적으로 제공하기 위해 Control Plane 앞단에는 **Internal Network Load Balancer**를 배치하여 단일 API endpoint를 제공하도록 설계했습니다. 

## 2.4. Worker Node 설계

Worker Node는 실제 애플리케이션 Pod가 실행되는 노드이며 서비스 특성을 고려하여 다음과 같이 노드 풀을 분리하였습니다.

### General Worker Node Pool

다음 서비스를 배치합니다.

- Web 서비스
- Backend 서비스
- 클러스터 모니터링 및 메트릭 수집 컴포넌트

### AI Worker Node Pool

AI 서비스는 일반 애플리케이션보다 높은 CPU 및 메모리 사용량을 요구할 수 있으므로 별도의 노드 풀로 분리하여 배치합니다. 이를 통해 AI 워크로드로 인해 다른 서비스의 성능이 영향을 받는 상황을 방지합니다.

노드 풀 분리는 노드 라벨(node label)과 Pod 스케줄링 정책을 활용하여 구현합니다.

```yaml
spec:
  template:
    spec:
      nodeSelector:
        workload: ai
```

## 2.5. 서비스 배포 구조

서비스는 Kubernetes Deployment 리소스를 이용하여 배포합니다.

각 서비스는 다음과 같은 구조로 구성됩니다.

| 서비스 | Kubernetes 리소스 |
| --- | --- |
| Web | Deployment + Service |
| Backend | Deployment + Service |
| AI | Deployment + Service |

Service 객체는 ClusterIP 타입으로 생성되며 Kubernetes 내부 DNS를 통해 서비스 간 통신이 이루어집니다.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: ai-service
spec:
  selector:
    app: ai
  ports:
    - port: 8000
      targetPort: 8000
  type: ClusterIP
```

예를 들어 backend 서비스는 다음과 같은 방식으로 AI 서비스를 호출할 수 있습니다.

```
http://ai-service:8000
```

## 2.6. 네트워크 구성 (CNI)

Kubernetes 네트워크 플러그인(CNI)은 Calico를, ipip 모드로 사용할 계획입니다. 

Calico는 IPIP, VXLAN, BGP 등 여러 네트워크 방식을 제공합니다. 

IPIP와 VXLAN은 오버레이 방식, BGP는 라우팅 기반 방식을 기반으로 합니다. 오버레이 방식은 BGP 사용 시 설정해 줘야 하는 BGP peer 설정, 토폴로지 설계 등의 단계 없이 구현이 가능해 더 구현이 더 간단하다는 장점을 갖습니다. 이와 같은 이유로 운영 복잡도를 낮추기 위해 오버레이 방식을 선택하였습니다. 

오버레이 방식의 IPIP와 VXLAN을 비교하면, IPIP는 VXLAN과 달리 UDP 캡슐화를 거치지 않기에 더 적은 오버헤드를 만들어 조금 더 높은 성능을 보입니다. 따라서 IPIP를 최종 네트워크 방식으로 채택하였습니다. 

```yaml
ipipMode: Always
```

추가적으로 Calico는 다음과 같은 기능을 제공합니다.

- NetworkPolicy 지원
- 서비스 간 네트워크 접근 제어 가능
- 클러스터 내부 트래픽 제어 기능 제공

이를 통해 다음과 같은 정책 구현이 가능합니다.

- Backend 서비스만 AI 서비스 접근 허용
    
    ```yaml
    apiVersion: networking.k8s.io/v1
    kind: NetworkPolicy
    metadata:
      name: allow-backend-to-ai
    spec:
      podSelector:
        matchLabels:
          app: ai
      policyTypes:
        - Ingress
      ingress:
        - from:
            - podSelector:
                matchLabels:
                  app: backend
    ```
    
- Web 서비스는 AI 서비스 직접 접근 차단 (web pod compromise 예방)

이와 같은 정책을 통해 내부 서비스 간 통신 범위를 최소화하여 보안을 강화할 수 있을 것입니다.

## 2.7. 환경 분리 전략

구축할 환경은 총 세 가지로 dev, staging, prod로 구성되며, 제한된 예산 내에서 구축, 운영되어야 하므로 상시 운영 환경은 dev와 prod로 제한하고, staging은 배포 직전 검증 단계에서 임의로 구축하여 점검 후 종료하는 전략을 채택하였습니다. 이러한 전략을 토대로 환경 구분 방법으로 클러스터 분리와 네임스페이스 분리 두 가지 경우를 활용한 여러 조합을 고민해 보았습니다. 

prod 환경은 실유저가 접속하는 민감한 환경으로, dev/staging 환경에서의 배포 실수, 리소스 간섭, 실험, 부하 주입 등의 영향을 받아서는 안 됩니다. 이를 위해 prod 환경은 클러스터 단위로 격리하기로 결정했습니다. 

dev 환경은 개발 인원들이 작업을 진행하는 공간으로, 이 역시 부하 테스트의 영향을 받는 것은 위험하다고 판단해 클러스터 단위로 분리하기로 결정했습니다.

이에 따라 세 환경 모두 각각의 클러스터를 구성하기로 결정했습니다. 

## 2.8. 노드 사이징

### 2.8.1. 서비스 상황

MAU 100만 서비스임을 가정하였을 때, 아래 자료들에서 말하는 일반 준수한 서비스의 경우 20%의 stickiness(DAU/MAU) 값을 갖는다는 점을 고려하여, DAU는 200,000명이 될 것이라고 추정했습니다.

https://www.statsig.com/perspectives/user-stickiness:-metrics-and-best-practices

https://foxdata.com/en/blogs/mastering-user-metrics-how-leveraging-mau-wau-dau-creates-stickier-smarter-apps/

- MAU: 100만 명
- Stickiness: 20% (일반 준수한 서비스)
- DAU: 20만 명

### 2.8.2. CCU, 피크 RPS를 통한 최대 Replica 계산

피크 동시 접속자 수(CCU)는 아래 문서를 참고하여 DAU의 1~3% 정도로 계산해 아래 표와 같은 값을 얻을 수 있었습니다. 

https://smartfoxserver.com/blog/decoding-dau-mau-and-ccu/

| 가정 | CCU 계산 | CCU |
| --- | --- | --- |
| 1% | 200,000 × 0.01 | 2,000 |
| 2% | 200,000 × 0.02 | 4,000 |
| 3% | 200,000 × 0.03 | 6,000 |

CCU를 중간 값인 4000으로 가정하고 피크 Request per User는 휴리스틱한 값으로, 약 20초에 한 번씩 요청을 보낸다고 가정하였을 때, 계산 결과 피크 RPS는 200이 되었습니다. 

- CCU: 4000
- 피크 Requset per User: 0.05 rps
- 피크 RPS: 200

정확한 값은 부하 테스트를 통해 확인할 수 있겠지만, 한 파드당 20개의 RPS를 처리할 수 있을 것이라 가정하였을 때 backend의 피크 replica는 10 pod가 되어야 합니다. 

- 20RPS/pod
- Replica: 10 pod = 200 (RPS)/ 20 (RPS/pod)

### 2.8.3. Pod Request, Limit 결정

백엔드 서비스가 Spring 기반이라는 점에서, 초기 pod의 request 값은 휴리스틱한 값으로 CPU 500m, Memory 1Gi로 설정하였습니다. 이후 운영 과정에서 메트릭을 수집해 request 값은 조정되어야 할 것입니다. limit 값은 두 배로 선정해 다음과 같이 선언할 계획입니다. 

```yaml
resources:
  requests:
    cpu: 500m
    memory: 1Gi
  limits:
    cpu: 1000m
    memory: 2Gi
```

AI 서비스는 일반 HTTP API 보다 1요청당 처리 비용이 크고, 요청이 집중될 경우 CPU, 메모리 사용량이 급격히 증가할 수 있습니다. 따라서 AI는 휴리스틱을 기반으로 아래와 같은 request 값을 설정하였습니다.

```yaml
resources:
  requests:
    cpu: 1000m
    memory: 2Gi
  limits:
    cpu: 2000m
    memory: 4Gi
```

### 2.8.4. 노드 사이징

(1) Control Plane

Control Plane 노드는 서비스 트래픽을 직접 처리하지 않지만 클러스터의 규모가 커질수록 API 요청(Deployment, HPA, Controller Reconcile 등), etcd I/O, 스케줄링 이벤트 부하가 증가합니다. 특히 본 설계는 스파이크 트래픽 대응을 위해 HPA로 Pod, Node 변동이 잦아질 수 있으므로 Control Plane에 일정 수준 이상의 여유 리소스를 확보하고자 합니다. 

- dev/staging: Control Plane 1대(t3.medium)
    - 목적: 기능 검증 및 개발 편의성
    - 한계: 장애 발생 시 클러스터 운영 중단 가능성이 있습니다.
- prod: Control Plane 3대(t3.large)
    - 목적: 고가용성(HA) 확보
    - 한계: etcd는 과반수 기반 합의(quorum)로 진행되므로 3대 구성 시 1대에 장애가 발생하여도 클러스터 운영이 지속됩니다.

(2) General Worker Node Pool

2.8의 위 계산 결과들에 따라서 General Worker Pool의 CPU는 0.5(CPU request) * 10(Replica) = 5대의 vCPU의 request를 필요로 하며 Memory는 1Gi (Memory Request)* 10(replica) = 10Gi의 request를 필요로 함을 산출할 수 있었습니다. 

백엔드 서비스가 Spring 기반이라는 점에서 CPU와 메모리를 모두 일정 수준 사용하는 서비스이며, 너무 작은 인스턴스를 사용할 경우 노드 수가 과도하게 증가해 운영 복잡도가 높아질 수 있습니다. 반대로 큰 인스턴스를 사용할 경우 노드 장애 발생 시 영향을 받는 pod의 수가 증가하고 비용 효율성이 낮을 수 있어, 적절한 리소스와 비용 균형을 고려해 t3.medium 인스턴스를 워커 노드 타입으로 선정했습니다. 

t3.medium은 CPU 2core, Memory 4GB로 Pod Request 값을 고려했을 때 (2/0.5 = 4, 4/1 =4) 한 노드에 4개의 파드가 들어갈 수 있습니다. 피크 request를 고려했을 때 (ceil(10/4)= 3) 최소 3개의 노드가 필요할 것으로 보입니다. 

실제 클러스터에서는 web, ai 서비스 및 시스템 Pod(CoreDNS, ingress controller, metrics 등)와 노드 장애 발생 시의 Pod 재스케줄도 고려해야 하므로 약 30%의 여유 리소스를 확보하도록 워커노드를 3대 이상으로 설계합니다.

3개로 구축을 완료한 뒤 부하테스트와 실제 유저 유입에 따른 메트릭을 고려하여 대수를 늘릴 예정입니다.  

(3) AI Worker Node Pool

AI 서비스는 요청당 비용이 크고, 모델, 전처리 로직에 따라 CPU, 메모리 사용량이 급격히 증가할 수 있습니다. 따라서 AI 워커로드는 General Pool과 분리하여 리소스 간섭(noisy neighbor)를 최소화합니다. 

AI Pod 리소스(초기값)

```yaml
resources:
  requests:
    cpu: 1000m
    memory: 2Gi
  limits:
    cpu: 2000m
    memory: 4Gi
```

AI의 피크 트래픽은 “전체 사용자 트래픽”과 1:1로 비례하지 않고, **AI 기능(공고 분석/이력서 분석) 호출 비율**에 의해 결정됩니다. 따라서 초기에는 아래와 같은 방식으로 산정합니다.

- (가정) 피크 시점 AI 호출이 전체 요청의 10%
- (가정) AI Pod 1개가 처리 가능한 RPS = 20 (부하 테스트로 확인 예정)
- AI 피크 RPS = 전체 피크 RPS × 10% = 200 * 0.1 = 20
- AI replica = ceil(AI 피크 RPS / 20) = 1

초기에는 최소 replica 1로 시작하고, 부하테스트 결과 및 프로덕션 메트릭을 기반으로 HPA 기준과 최대 replica를 조정합니다. 

AI Pod Request가 CPU 1 core, Memory 2Gi 이므로 t3.medium(2core/4Gi) 기준으로 2개 Pod까지 수용이 가능하나, 시스템 DaemonSet, kubelet, CNI, 순간적인 CPU spike, 노드 장애 시 재스케줄에 필요한 여유 등을 고려하면 AI 전용 노드는 최소 1대에서 2대부터 시작하는 것이 안전하다고 판단했습니다. 

초기에는 최소 용량으로 시작하고 부하테스트 결과로 확장합니다. 

위 내용을 기반으로 세운 dev, staging, prod 환경의 구성은 다음과 같습니다. 

**dev**

|  | 인스턴스 타입  | 인스턴스 개수  |
| --- | --- | --- |
| control plane | t3.medium | 1 |
| 워커 노드  | t3.medium | 2 |
| egress proxy | t3.micro | 1 |

staging

|  | 인스턴스 타입  | 인스턴스 개수  |
| --- | --- | --- |
| control plane | t3.medium | 1 |
| 워커 노드  | t3.medium | 2 |
| egress proxy | t3.micro | 1 |

**prod**

|  | 인스턴스 타입  | 인스턴스 개수  |
| --- | --- | --- |
| control plane | t3.large | 3(quorum) |
| 워커 노드  | t3.medium | 3+ |
| egress proxy | t3.micro | 2(multi AZ) |
- t3.micro **$0.0104/hr**
- t3.medium **$0.0416/hr**
- t3.large **$0.0832/hr**
- 환율(USD/KRW): **1 USD = 1,484.4399 KRW (2026-03-04)**

위 정보를 고려하여 21일간 가동(504시간)할 때 아래 표와 같은 결과를 얻었습니다. staging 서버를 prod 환경과 완전히 일치하도록 두는 것이 좋지만, 예산이 한정적이라는 점을 참작하여 인스턴스의 개수는 dev 환경과 일치하도록 결정하였습니다. 

(1) 상시 운영 비용 (21일 기준)

| 환경 | 구성 | USD | KRW(약) |
| --- | --- | --- | --- |
| dev | medium×3 + micro×1 | **$68.14** | **₩101,151** |
| prod | large×3 + medium×3 + micro×2 | **$199.18** | **₩295,672** |
| **합계** |  | $267.32 | **₩396,823** |

(2) 임시 운영 비용 (3일 72시간) 

| 환경 | 구성 | USD | KRW(약) |
| --- | --- | --- | --- |
| staging | medium×3 + micro×1 | $9.73 | **₩14,450** |
| **합계** |  | $9.73 | **₩14,450** |

## 2.9. HPA 및 Cluster Autoscaler

### 2.9.1. Pod 단위 수평 확장(HPA)

애플리케이션 확장은 Horizontal Pod Autoscaler(HPA)를 통해 수행합니다. HPA는 CPU 또는 메모리 사용률을 기준으로 Pod 수를 자동으로 조절합니다.

HPA는 평상시에는 불필요한 리소스 사용을 줄이고, 스파이크 트래픽 시에는 빠르게 Pod 수를 늘려 처리량을 확보하기 위해 적용합니다. 초기 기준은 구현 단순성을 고려하여 CPU 사용률 기반으로 설정하였습니다. 

CPU 사용률 70%는 급격한 포화 상태에 도달하기 전에 확장을 시작하면서도 과도하게 민감한 확장을 방지하기 위한 초기값이며, 이후 부하 테스트와 운영 메트릭을 기반으로 조정할 계획입니다.

- Web 서비스
    - 최소 Pod 수: 2
    - 최대 Pod 수: 5
    - CPU 사용률 70% 기준 확장
- Backend 서비스
    - 최소 Pod 수: 2
    - 최대 Pod 수: 10
    - CPU 사용률 70% 기준 확장
    
    ```yaml
    apiVersion: autoscaling/v2
    kind: HorizontalPodAutoscaler
    metadata:
      name: backend-hpa
    spec:
      scaleTargetRef:
        apiVersion: apps/v1
        kind: Deployment
        name: backend
      minReplicas: 2
      maxReplicas: 10
      metrics:
      - type: Resource
        resource:
          name: cpu
          target:
            type: Utilization
            averageUtilization: 70
    ```
    
- AI 서비스
    - 최소 Pod 수: 2
    - 최대 Pod 수: 5
    - CPU 사용률 70% 기준 확장

HPA 적용을 위해 클러스터에 metrics-server를 설치할 계획입니다. 

### 2.9.2. Node 단위 확장(Cluster Autoscaler)

Pod 확장으로 인해 노드 자원이 부족해질 경우 Pod가 Pending 상태가 될 수 있습니다. 이 경우 Cluster Autoscaler가 Worker Node Auto Scaling을 통해 노드를 추가하고 Pending Pod를 새 노드에 스케줄되도록 합니다. 

1. HPA가 Pod 수 증가
2. 노드 자원이 부족하면 Pod가 Pending 상태 발생
3. Cluster Autoscaler가 노드 풀의 AutoScalingGroup을 확장
4. 새로운 노드 생성 후 Pod 스케줄링

Cluster Autoscaler를 배포하여 Pod 확장과 노드 확장이 함께 동작하도록 구현할 것입니다. 

## 2.10. 상태 저장 데이터 처리 전략

초기 Kubernetes 도입 단계에서는 **Stateless 서비스만 클러스터에 배포합니**다. 상태 저장 데이터는 기존과 동일하게 외부 Managed 서비스를 사용합니다.

- 사용자 데이터: RDS
- 파일 데이터(이력서, 포트폴리오): S3(Object Storage)

이러한 구조를 통해 Kubernetes 클러스터의 복잡도를 낮추고 데이터 안정성을 유지할 수 있습니다.

향후 Stateful 워크로드가 필요해질 경우에는 CSI(Container Storage Interface)를 기반으로 EBS Persistent Volume을 도입할 수 있을 것입니다. 다만, 초기에는 장애, 백업, 복구 체계가 복잡해질 수 있으므로 도입 우선순위를 낮게 두고자 합니다. 

## 2.11 클러스터 컴포넌트 정리

### 클러스터 필수 컴포넌트

kubeadm으로 클러스터 만들면 자동으로 생성 

| 컴포넌트 | 역할 |
| --- | --- |
| kube-apiserver | 모든 kubectl, API 요청 처리 |
| etcd | 클러스터 상태 저장 |
| kube-scheduler | Pod를 어느 노드에 배치할지 결정 |
| kube-controller-manager | 다양한 컨트롤러 실행 |

### Cluster Networking Components

| 컴포넌트 | 리소스 |
| --- | --- |
| calico-node | DaemonSet |
| calico-kube-controllers | Deployment |

### 서비스

| 서비스 | 리소스 |
| --- | --- |
| web | Deployment, Service |
| backend | Deployment, Service |
| ai | Deployment, Service |

### 운영에 필요한 추가 배포 요소

| 컴포넌트 | 리소스 | 역할 |
| --- | --- | --- |
| CoreDNS | Deployment | 클러스터 DNS |
| metrics-server | Deployment | HPA 메트릭 |
| cluster-autoscaler | Deployment | 노드 자동 확장 |
| ingress controller | Deployment, Service | 외부 트래픽 |
| cert-manager | Deployment | TLS 자동 발급 |

### 모니터링

| 컴포넌트 | 리소스 |
| --- | --- |
| Prometheus | StatefulSet, Service |
| Grafana | Deployment, Service |
| node-exporter | DaemonSet |
| alertmanager | StatefulSet |

# 3. 오케스트레이션(Deployment/ReplicaSet) 및 운영 전략

## 3.1. Deployment/ReplicaSet 기반 파드 확장

Kubernetes에서는 애플리케이션의 원하는 상태(desired state)를 선언적으로 정의하고, 컨트롤러가 이를 지속적으로 유지하는 방식으로 워크로드를 관리합니다. 본 시스템에서는 애플리케이션 배포 및 파드 관리를 위해 **Deployment 리소스**를 사용할 계획입니다. 

Deployment는 내부적으로 **ReplicaSet을 생성 및 관리**하며, 지정된 수의 Pod가 항상 유지되도록 합니다. 만약 Pod가 장애로 종료되거나 노드 장애로 인해 삭제될 경우, ReplicaSet 컨트롤러가 자동으로 새로운 Pod를 생성하여 원하는 상태를 유지합니다.

또한 Deployment는 Horizontal Pod Autoscaler(HPA)와 연동하여 트래픽 증가 시 Pod 수를 자동으로 확장할 수 있습니다. HPA는 CPU 사용률 등의 메트릭을 기반으로 Replica 수를 조정하며, 이를 통해 서비스 트래픽 변화에 탄력적으로 대응할 것입니다.

## 3.2. Deployment 기반 Rolling Update(무중단 배포)

서비스 업데이트 시에는 **Deployment의 Rolling Update 전략**을 사용하여 무중단 배포를 수행할 계획입니다. Rolling Update는 새로운 버전의 Pod를 점진적으로 생성하면서 기존 Pod를 순차적으로 종료하는 방식으로 동작합니다.

이를 통해 서비스 가용성을 유지하면서 애플리케이션을 업데이트할 수 있습니다.

Rolling Update 과정에서 안정성을 확보하기 위해 다음 설정을 사용합니다.

- **readinessProbe**
    
    새로운 Pod가 정상적으로 요청을 처리할 수 있는 상태가 되었을 때만 Service의 엔드포인트에 등록됩니다.
    
- 배포 전략 설정
    - Blue/Green도 가능하지만 Deployment 기본 기능이 아니고, Service/Ingress 스위칭 또는 Argo Rollouts로 구현해야 한다는 점에서 기본 전략인 Rolling Update를 선택했습니다.
- **rollingUpdate 전략 설정**
    - maxSurge: 배포 중 추가로 생성할 수 있는 Pod 수
        - maxSurge 값을 크게 설정할 경우 동시에 여러 Pod가 시작되면서 Pod 시작 시 CPU 사용량이 늘어나는 패턴을 원인으로 CPU 사용량이 급격히 증가할 수 있습니다. 이를 방지하고, 안정적인 배포를 위해 maxSurge를 1로 설정합니다.
    - maxUnavailable: 배포 중 서비스에서 없어도 되는 Pod의 최대 개수
        - 한 파드를 먼저 띄우고 준비되면 한 파드를 내리는 방식으로 진행해 기존 서비스 capacity가 줄지 않도록 하여 가용성을 높일 계획입니다.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
spec:
  replicas: 10
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
```

이를 통해 배포 과정에서도 일정 수준 이상의 서비스 가용성을 유지할 것입니다. 

## 3.3. Pod-affinity와 Pod Anti-affinity

Pod Affinity는 통신 효율성을 높이기 위한 기술입니다. 서로 자주 통신하는 Pod들을 동일 노드 또는 동일 AZ와 같은 가까운 장애 도메인에 배치하는 전략을 취하여 네트워크 지연(latency)을 줄입니다. 하지만 본 서비스에서는 통신 효율보다 가용성을 더욱 중시하기에 초반에는 도입하지 않기로 결정했습니다. 이후 성능 병목 현상이 크게 발생하는 것이 관측될 경우 고려해 볼 계획입니다. 

같은 종류의 Pod가 한 노드에 몰리는 경우, 해당 노드에 장애 발생 시 같은 종류의 Pod 여러 개가 한 번에 영향을 받게 됩니다. 이를 예방하기 위해 같은 종류의 Pod가 특정 노드에 집중되지 않도록 하는 Pod Anti-affinity를 적용하여 Pod를 여러 노드에 분산 배치할 계획입니다. 

Topology Spread Constraints는 필요 시에 도입하여 Pod가 더 균등하게 분산되도록 할 계획입니다.

```yaml
spec:
  template:
    spec:
      affinity:
        podAntiAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
            - weight: 100
              podAffinityTerm:
                labelSelector:
                  matchExpressions:
                    - key: app
                      operator: In
                      values:
                        - backend
                topologyKey: kubernetes.io/hostname
                
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: kubernetes.io/hostname
          whenUnsatisfiable: ScheduleAnyway
          labelSelector:
            matchLabels:
              app: backend
        - maxSkew: 1
          topologyKey: topology.kubernetes.io/zone
          whenUnsatisfiable: ScheduleAnyway
          labelSelector:
            matchLabels:
              app: backend
```

## 3.4.장애 시 재시작 정책 및 자가 치유(Self-healing)

Kubernetes는 컨트롤러 기반 구조를 통해 애플리케이션의 자가 치유(Self-healing)를 제공합니다.

Pod 내부 컨테이너가 비정상적으로 종료될 경우 kubelet이 자동으로 컨테이너를 재시작하며, 노드 장애가 발생할 경우 해당 노드에 배치된 Pod는 다른 노드로 재스케줄됩니다.

또한 startupProbe, livenessProbe와 readinessProbe를 활용하여 애플리케이션 상태를 지속적으로 점검합니다.

- startupProbe: Spring 기반 애플리케이션은 초기 기동 시간이 상대적으로 길 수 있으므로, 필요 시 startupProbe를 함께 적용하여 초기 구동 중 livenessProbe에 의해 불필요한 재시작이 발생하지 않도록 할 계획입니다.
- livenessProbe: 애플리케이션이 정상적으로 동작하지 않을 경우 컨테이너를 재시작합니다.
- readinessProbe: Pod가 요청을 처리할 준비가 되었을 때만 Service 엔드포인트에 등록됩니다.


```yaml
startupProbe:
  httpGet:
    path: /actuator/health
    port: 9101
  failureThreshold: 30 # 30번 연속 실패 시 
  periodSeconds: 10 # 10초 마다

livenessProbe:
  httpGet:
    path: /actuator/health
    port: 9101
  initialDelaySeconds: 30
  periodSeconds: 10

readinessProbe:
  httpGet:
    path: /actuator/health
    port: 9101
  initialDelaySeconds: 10
  periodSeconds: 5 
  failureThreshold: 3
```

이를 통해 장애 발생 시 서비스 영향 범위를 최소화하고 안정적인 서비스 운영이 가능할 것입니다.

## 3.5. 배포 도구

애플리케이션 배포 및 Kubernetes 리소스 관리를 위해 Helm을 사용할 계획입니다. Helm은 Kubernetes 패키지 매니저로 애플리케이션 배포에 필요한 Deployment, Service, ConfigMap 등의 리소스를 템플릿 기반으로 관리할 수 있습니다. 

Helm Chart를 사용하면 환경(dev, staging, prod)에 따라 설정 값을 분리하여 관리할 수 있으며, 배포 과정의 일관성을 유지할 수 있습니다.

또한 GitHub Actions 기반 CI/CD 파이프라인과 연동하여 이미지 빌드 및 배포 과정을 자동화할 계획입니다.

## 3.6. 모니터링 및 장애 알림

클러스터 상태 및 애플리케이션 성능 모니터링을 위해 Prometheus 기반 메트릭 수집과 Grafana 대시보드를 구성할 계획입니다. 또한 Node Exporter를 통해 노드 수준 메트릭을 수집하고, metrics-server를 통해 HPA를 위한 리소스 사용률 메트릭을 제공하도록 할 것입니다. 

이때 Prometheus는 Stateful하다는 특징을 갖기에 이외 구성 요소 구성 완료 후에 도입할 예정입니다. 

## 3.7. ConfigMap, Secret 명세

### 파일 목록

- 프론트엔드
    - `frontend-config.yaml`
- 백엔드
    - `backend-config.yaml`
    - `backend-secret.yaml`
- 인공지능
    - `ai-config.yaml`
    - `ai-secret.yaml`

### 파일 예시

- 프론트엔드
    - `frontend-config.yaml`
        
        ```yaml
        apiVersion: v1
        kind: ConfigMap
        metadata:
          name: frontend-config
        data:
          VITE_API_BASE_URL: "https://dev.scuad.kr"
        ```
        
- 백엔드
    - `backend-config.yaml`
        
        ```yaml
        apiVersion: v1
        kind: ConfigMap
        metadata:
          name: backend-config
        data:
          # --- AWS S3 ---
          AWS_S3_BUCKET: "scuad-project"
          AWS_REGION: "ap-northeast-2"
        
          # --- AI Service ---
          AI_SERVICE_URL: "http://internal-scuad-dev-internal-alb-1174286795.ap-northeast-2.elb.amazonaws.com"
        
          # --- Kakao OAuth ---
          KAKAO_REDIRECT_URI: "https://dev.scuad.kr/api/v1/auth/kakao/callback"
        
          # --- JWT ---
          JWT_ACCESS_TOKEN_EXPIRATION: "1800000"
          JWT_REFRESH_TOKEN_EXPIRATION: "1209600000"
        
          # --- Application ---
          SERVER_PORT: "8080"
          APP_FRONTEND_URL: "https://dev.scuad.kr"
        
          # --- Profile ---
          SPRING_PROFILES_ACTIVE: "dev"
        
          # --- docker compose / image info ---
          ECR_REGISTRY: "209192769586.dkr.ecr.ap-northeast-2.amazonaws.com"
          BACKEND_REPO: "scuad-backend"
          BACKEND_TAG: "develop-latest"
        
          # --- proxy ---
          HTTP_PROXY: "http://10.1.1.73:3128"
          HTTPS_PROXY: "http://10.1.1.73:3128"
          NO_PROXY: "localhost,127.0.0.1,10.0.0.0/8,.amazonaws.com"
          JAVA_TOOL_OPTIONS: "-Dhttp.proxyHost=10.1.1.73 -Dhttp.proxyPort=3128 -Dhttps.proxyHost=10.1.1.73 -Dhttps.proxyPort=3128 -Dhttp.nonProxyHosts=localhost|127.*|10.*|*.amazonaws.com"
        ```
        
    - `backend-secret.yaml`
        
        ```yaml
        apiVersion: v1
        kind: Secret
        metadata:
          name: backend-secret
        type: Opaque
        stringData:
          # --- DATABASE ---
          DB_HOST: "my-db-host"
          DB_PORT: "3306"
          DB_SCHEMA: "my-db-schema"
          DB_USERNAME: "my-db-username"
          DB_PASSWORD: "my-db-password"
        
          # --- AWS S3 ---
          AWS_ACCESS_KEY: "my-aws-access-key"
          AWS_SECRET_KEY: "my-aws-secret-key"
        
          # --- Kakao OAuth ---
          KAKAO_CLIENT_ID: "my-kakao-client-id"
          KAKAO_CLIENT_SECRET: "my-kakao-client-secret"
        
          # --- JWT ---
          JWT_SECRET: "my-jwt-secret"
        
          # --- Load Test ---
          LOADTEST_SECRET: "my-loadtest-secret"
        ```
        
- 인공지능
    - `ai-config.yaml`
        
        ```yaml
        apiVersion: v1
        kind: ConfigMap
        metadata:
          name: ai-config
        data:
          PROFILE: "DEV"
          USE_MOCK: "false"
        
          WEAVIATE_HOST: "127.0.0.1"
          WEAVIATE_PORT: "8080"
          WEAVIATE_GRPC_PORT: "50051"
        
          LLM_PROVIDER: "gemini"
          OPENAI_MODEL: "gpt-4o-mini"
          GOOGLE_MODEL: "gemini-3-flash-preview"
          VLLM_BASE_URL: "https://......./v1"
          VLLM_MODEL: "Qwen/Qwen3-8B-FP8"
          EMBEDDING_MODEL: "openai/text-embedding-3-small"
        
          LANGFUSE_BASE_URL: "http://127.0.0.1:3000"
        
          AWS_REGION: "ap-northeast-2"
          AWS_S3_BUCKET_NAME: "scuad-project"
        
          # forward proxy
          HTTP_PROXY: "http://10.1.1.73:3128"
          HTTPS_PROXY: "http://10.1.1.73:3128"
          NO_PROXY: "localhost,127.0.0.1,10.0.0.0/8,amazonaws.com"
        ```
        
    - `ai-secret.yaml`
        
        ```yaml
        apiVersion: v1
        kind: Secret
        metadata:
          name: ai-secret
        type: Opaque
        stringData:
          # --- API / LLM Keys ---
          OPENAI_API_KEY: "my-openai-api-key"
          GOOGLE_API_KEY: "my-google-api-key"
          LANGFUSE_SECRET_KEY: "my-langfuse-secret-key"
          LANGFUSE_PUBLIC_KEY: "my-langfuse-public-key"
        
          # --- AWS ---
          AWS_ACCESS_KEY_ID: "my-aws-access-key-id"
          AWS_SECRET_ACCESS_KEY: "my-aws-secret-access-key"
        
          # --- DATABASE ---
          DB_HOST: "my-db-host"
          DB_PORT: "3306"
          DB_NAME: "my-db-name"
          DB_USER: "my-db-user"
          DB_PASSWORD: "my-db-password"
        ```
        

### 사용예시

```yaml
envFrom:
  - configMapRef:
      name: backend-config
  - secretRef:
      name: backend-secret
```

# 부록 A

**A-1. 애플리케이션 워크로드 (namespace: app)**

- web (Deployment, Service, HPA)
- backend (Deployment, Service, HPA)
- ai (Deployment, Service, HPA)
- Ingress

**A-2. 클러스터 필수 시스템 (namespace: kube-system)**

- CoreDNS
- kube-proxy
- CNI: calico-node, calico-kube-controllers (Calico 사용)
- metrics-server (HPA용, Deployment)

**A-3. 트래픽 (namespace: ingress-nginx or ingress)**

- ingress controller (Deployment,Service)
- cert-manager (TLS 자동화)

**A-4. 오토스케일 (namespace: kube-system or autoscaler)**

- cluster-autoscaler (Deployment)

**A-5. 모니터링,로깅 (namespace: monitoring, logging)**

- Prometheus (StatefulSet, Service), Grafana (Deployment, Service)
- node-exporter (DaemonSet)
- Loki + promtail / fluent-bit

**A-6. 스토리지 (namespace: openebs or kube-system) — 향후 도입**

- OpenEBS (LocalPV LVM 또는 다른 엔진)
- 또는 AWS EBS CSI Driver(선택)