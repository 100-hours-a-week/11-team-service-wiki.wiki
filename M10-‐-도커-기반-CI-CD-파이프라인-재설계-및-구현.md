## 목차

- [1. CI/CD 재설계 배경](#1-cicd-재설계-배경)
- [2. 목표](#2-목표)
- [3. 결정](#3-결정)
- [4. 구현](#4-구현)
  - [4.1. CI 파이프라인 흐름](#41-ci-파이프라인-흐름)
  - [4.2. CD 파이프라인 흐름](#42-cd-파이프라인-흐름)
  - [4.3. 브랜치별 동작 비교](#43-브랜치별-동작-비교)
  - [4.4. 향후 계획](#44-향후-계획)
- [5. 결과](#5-결과)
- [6. 회고](#6-회고)

## 1. CI/CD 재설계 배경

### V1 방식의 문제점

M9에서 도커 기반 배포 구조로 전환됨에 따라 기존 CI/CD 파이프라인도 이에 맞게 재설계가 필요했습니다.

**기존 V1 배포 방식**

- 단일 인스턴스에 SSH로 직접 접속하여 서버를 종료 후 재시작하는 방식
- WireGuard VPN을 통해 인스턴스에 직접 접근

**V2 전환 후 호환되지 않는 문제**

- Multi AZ와 ASG가 도입되면서 인스턴스 IP가 고정되지 않아 배포할 때마다 타겟이 달라지는 문제
- 인스턴스가 Public Subnet에서 Private Subnet으로 이동하면서 GitHub Actions Runner가 인스턴스에 직접 접근 불가한 문제

## 2. 목표

도커 컨테이너 환경에 맞는 CI/CD 파이프라인을 재설계하고 구현이 목표입니다.

- GitHub Actions Runner에서 도커 이미지를 빌드하여 ECR에 푸시
- Private Subnet 인스턴스에 SSM를 통해 배포 명령 전달
- 브랜치(develop / release/** / main)별로 환경을 분리하여 독립 배포
- 환경별 설정값을 Parameter Store로 중앙 관리

## 3. 결정

### Private Subnet 접근 및 동적 타겟 배포 문제 → SSM Session Manager

```
Github Actions Runner → SSM → Private Subnet 인스턴스
```

- 인스턴스 IP가 아닌 EC2 태그로 타겟 지정
- IAM 기반 접근 제어로 권한 관리 통합

### 이미지 태그 전략 → 환경 prefix + Git SHA

```bash
develop    → develop-{SHA::7}  +  develop-latest
release/** → staging-{SHA::7}  +  staging-latest
main       → main-{SHA::7}     +  main-latest
```

### 브랜치 전략 → 3단계 환경 분리

```
develop    → develop 환경
release/** → staging 환경
main       → production 환경
```

## 4. 구현

### 4.1. CI 파이프라인 흐름
<img width="700" alt="ci-v2 drawio" src="https://github.com/user-attachments/assets/f93d372d-a3d5-4f36-9e78-1f155a36f0bf" />


### 4.2. CD 파이프라인 흐름

<img width="700" alt="cd-v2 drawio" src="https://github.com/user-attachments/assets/c5957840-39b8-47ee-8a87-b885ff4709f3" />


### 4.3. 브랜치별 동작 비교

| 단계 | develop | release/** | main |
|---|---|---|---|
| 대상 환경 | dev | staging | prod |
| 이미지 태그 | develop-{SHA} | staging-{SHA} | main-{SHA} |
| 테스트 (CI) | ✅ | ✅ | ❌ |
| Static Analysis (CI) | ✅ | ❌ | ❌ |
| 배포 (CD) | ✅ | ✅ | ✅ |

### 4.4. 향후 계획

현재 SSM Run Command로 실행 중인 인스턴스에 직접 배포하는 방식을 사용하고 있습니다. 추후 ASG Instance Refresh 기반의 Blue-Green 배포 방식으로 전환할 예정입니다.

```
현재: SSM Run Command → 실행 중인 인스턴스에 직접 배포
예정: ASG Instance Refresh → 새 인스턴스 띄우고 트래픽 전환 (무중단)
```

## 5. 결과

| 항목 | V1 (이전) | V2 (이후) |
|---|---|---|
| Private Subnet 접근 | WireGuard VPN + SSH | SSM Run Command |
| 배포 타겟 지정 | 고정 IP | EC2 태그 기반 동적 타겟 |
| 환경변수 관리 | GitHub Secrets 개별 등록 | Parameter Store 중앙 관리 |
| 이미지 버전 관리 | S3 아티팩트 결과물 보존 | 환경별 SHA 태그 |
| 배포 환경 분리 | develop / main (2단계) | dev / staging / prod (3단계) |
| 테스트 환경 | Runner 로컬 환경 | 도커 컨테이너 (운영 환경 동일) |
| 무중단 배포 | ❌ | Instance Refresh (전환 예정) |

## 6. 회고

**Keep**

- SSM + 태그 기반 타겟팅으로 동적 인프라 대응
- Parameter Store로 환경변수 중앙 관리

**Problem**

- 현재 배포 방식이 실행 중인 컨테이너를 직접 교체 → 순간적인 서비스 중단 발생 가능
- SSM 명령 실패 시 롤백 자동화 없음

**Try**

- ASG Instance Refresh로 무중단 배포 전환
- 배포 실패 시 자동 롤백 구현
