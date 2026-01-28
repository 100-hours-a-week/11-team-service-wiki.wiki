본 문서는 CI와 CD 작업의 전체 흐름도, 프론트엔드, 백엔드, 인공지능 각 레포지토리의 파이프라인 다이어그램, 그리고 구현 코드로 구성됩니다. 


# 목차

# 목차

- [1. CI 파이프라인](#1-ci-파이프라인)
  - [1.1. 배포 방식을 통일하기 위한 아티팩트 저장소 변경](#11-배포-방식을-통일하기-위한-아티팩트-저장소-변경)
  - [1.2. CI 파이프라인 구현](#12-ci-파이프라인-구현)
    - [1.2.1. Frontend](#121-frontend)
    - [1.2.2. Backend](#122-backend)
    - [1.2.3. AI](#123-ai)

- [2. CD 파이프라인](#2-cd-파이프라인)
  - [2.1. 인스턴스 추가 세팅 사항](#21-인스턴스-추가-세팅-사항)
  - [2.2. CD 파이프라인 구현](#22-cd-파이프라인-구현)
    - [2.2.1. Frontend](#221-frontend)
    - [2.2.2. Backend](#222-backend)
    - [2.2.3. AI](#223-ai)

- [3. 트러블 슈팅](#3-트러블-슈팅)
  - [3.1. 데이터베이스 스키마 구조 변경으로 인한 배포 실패](#31-데이터베이스-스키마-구조-변경으로-인한-배포-실패)
    - [3.1.1. 문제 발생 배경](#311-문제-발생-배경)
    - [3.1.2. 문제 현상](#312-문제-현상)
    - [3.1.3. 문제 원인 분석](#313-문제원인-분석)
    - [3.1.4. 선택한 해결 방안](#314-선택한-해결-방안)
    - [3.1.5. 향후 개선 계획](#315-향후-개선-계획)


# 1. CI 파이프라인

사용하는 CI 도구는 Github Actions로, 깃헙 레포지토리에 PR이 생성되는 때를 트리거 시점으로 하여 CI가 구동됩니다.

빌드, 단위/통합 테스트, 정적 분석의 일련의 과정을 거친 후 빌드 산출물/코드 스냅샷이 S3에 저장, 아카이빙됩니다. 

<br>

**CI 전체 파이프라인 다이어그램 (구현 전)**

<img width="700" alt="ci-cd drawio_1" src="https://github.com/user-attachments/assets/7f5c1d75-195f-4682-944c-0b4097417a8a" /><br>

**CI 전체 파이프

라인 다이어그램 (구현 후)**

<img width="700" alt="ci-cd-ci drawio_1" src="https://github.com/user-attachments/assets/96ffc238-25c9-44e3-9e2a-d22649103e23" /><br>

<br>

## 1.1. 배포방식을 통일화 하기 위한 아티팩트 저장소 변경

### 변경 배경

구분 | 기존 방식 | 문제점
-- | -- | --
main | S3에서 아티팩트 다운로드 | 브랜치별 배포 방식 불일치
develop | GitHub Artifacts → SCP 전송 | 관리 복잡성 증가

기존에는 main 브랜치와 develop 브랜치가 서로 다른 배포 방식을 사용하고 있었습니다.

main 브랜치는 S3에서 아티팩트를 다운로드하여 배포하고, develop 브랜치는 GitHub Artifacts에 30일간 저장한 뒤 SCP로 전송하는 방식이었습니다. 이러한 불일치를 해소하고자 저장소를 통일하기로 결정했습니다.

### 변경 내용

모든 빌드 결과물을 S3에 업로드하는 것으로 통일했습니다.

main 브랜치의 빌드 결과물은 `/releases/{version}/be-0.0.1.jar` 경로에 영구 보관되며, develop 브랜치의 빌드 결과물은 `/snapshot/{version}/be-0.0.1-SNAPSHOT.jar` 경로에 저장되어 릴리즈와 스냅샷이 명확히 구분됩니다.

S3에 수명 주기 규칙 추가로  `snapshots/`  하위 디렉토리에 30일이 지나면 삭제되도록 규칙을 추가하였습니다.
<img width="600" src="https://github.com/user-attachments/assets/e6abac69-dfcd-499e-921b-1b023f5e87e9" /> 

## 1.2. CI 파이프라인 구현

### 1.2.1. Frontend

**CI 파이프라인 다이어그램**

<img width="600" src="https://github.com/user-attachments/assets/0fb9e495-5aa3-4b2e-bba7-06db55bdc4ad" />

**CI Workflow**

[**ci.yml 소스코드**](https://github.com/100-hours-a-week/11-team-service-cloud/blob/develop/ci-cd/frontend/ci.yml)

### 1.2.2. backend

**CI 파이프라인 다이어그램**

<img width="600" src
="https://github.com/user-attachments/assets/927e7b56-54ce-4637-a500-cbc1270c6f42" />

**CI Workflow**

[**ci.yml 소스코드**](https://github.com/100-hours-a-week/11-team-service-cloud/blob/develop/ci-cd/backend/ci.yml)

### 1.2.3. Ai

**CI 파이프라인 다이어그램**

<img width="600" src
="https://github.com/user-attachments/assets/600660f8-012f-48b6-9a86-ca29d76e22b8" />

**CI Workflow**

[**ci.yml 소스코드**](https://github.com/100-hours-a-week/11-team-service-cloud/blob/develop/ci-cd/ai/ci.yml)


# 2. CD 파이프라인

**CD 전체 파이프라인 다이어그램**

<img width="600" src
="https://github.com/user-attachments/assets/10ce0c66-1265-4ac1-b853-0990707ef09c" />

## 2.1 인스턴스 추가 세팅 사항

릴리즈 배포물을 다운로드 하는 단계에서, EC2의 S3 접근 권한이 필요하여 아래 두 단계를 추가로 진행했습니다. 

- EC2에 S3 읽기 권한 IAM role 부여
- 인스턴스에 aws cli 설치

## 2.2 CD 파이프라인 구현

### 2.2.1. Frontend

**CD 파이프라인 다이어그램**

<img width="600" src="https://github.com/user-attachments/assets/e1ea6643-f259-4da8-8340-a55ea95ebfba" />

**CD Workflow**

[**cd.yml 소스코드**](https://github.com/100-hours-a-week/11-team-service-cloud/blob/develop/ci-cd/frontedn/cd.yml)

### 2.2.2. backend

**CD 파이프라인 다이어그램**

<img width="600" src="https://github.com/user-attachments/assets/92931ae5-93c0-4fad-b673-6dcdfb61c839" />

**CD Workflow**

[**cd.yml 소스코드**](https://github.com/100-hours-a-week/11-team-service-cloud/blob/develop/ci-cd/backend/cd.yml)

### 2.2.3. Ai

**CD 파이프라인 다이어그램**

<img width="600" src="https://github.com/user-attachments/assets/de61e297-9d93-4cea-b98b-bbeff3f0ca54" />

**CD Workflow**

[**cd.yml 소스코드**](https://github.com/100-hours-a-week/11-team-service-cloud/blob/develop/ci-cd/ai/cd.yml)

# 3. 트러블 슈팅 
## 3.1 데이터베이스 스키마 구조 변경으로 인한 배포 실패

## 3.1.1 문제 발생 배경

CI 파이프라인의 빌드 속도를 개선하기 위해 테스트 환경에서 MySQL 대신 H2 인메모리 데이터베이스를 사용하도록 구성했습니다. H2는 별도의 데이터베이스 서버 없이 JVM 내에서 실행되어 CI 환경 구성이 단순하고 테스트 실행 속도가 빠르다는 장점이 있습니다.

## 3.1.2. 문제 현상

CI 파이프라인은 정상적으로 통과했으나, 실제 배포 환경에서 애플리케이션 실행 시 데이터베이스 스키마 구조 불일치로 인한 배포 실패로 이어졌습니다.

```
Schema-validation: 
wrong column type encountered in 
column [fingerprint_hash] in table [job_posts]; 
found [char (Types#CHAR)], 
but expecting [varchar(64) (Types#VARCHAR)]
```

## 3.1.3. 문제원인 분석

### 1. 테스트 환경과 운영 환경의 불일치

CI 환경에서는 H2 데이터베이스와 `ddl-auto: create-drop` 설정을 사용하여 애플리케이션 실행 시 스키마가 자동 생성됩니다. 반면 배포 환경에서는 MySQL을 사용하며, 스키마 변경이 자동으로 반영되지 않아 엔티티 구조와 실제 테이블 구조 간 불일치가 발생했습니다.

### 2. 환경변수 및 설정 검증 부재**

CI 환경에서 H2 전용 설정을 사용하기 때문에 MySQL 연결 정보, 환경변수 누락 등의 설정 오류를 사전에 감지하지 못했습니다.

### 해결 방안 검토

**방안 1: 데이터베이스 마이그레이션 도구 도입 (Flyway / Liquibase)**

**개요**

SQL 기반 또는 XML/YAML 기반의 마이그레이션 스크립트를 버전 관리하여 스키마 변경 이력을 추적하고, 애플리케이션 실행 시 자동으로 마이그레이션을 수행합니다.

**장점**

- 스키마 변경 이력을 코드로 관리하여 추적 및 롤백 가능
- 운영 환경에서 안전한 스키마 변경 보장
- 팀원 간 스키마 변경 사항 공유 용이

**단점**

- 도구 학습 및 초기 설정 비용 발생
- 모든 스키마 변경 시 DDL 스크립트 작성 필요
- MVP 단계에서 잦은 스키마 변경 시 관리 부담 증가

**방안 2: 개발환경 프로필 분리**

**개요**

Spring Profile을 활용하여 환경별로 `ddl-auto` 옵션을 다르게 설정합니다. 개발 환경에서는 `create-drop`으로 스키마를 자동 생성하고, 배포 환경에서는 `validate` 또는 `update`를 사용합니다.

**장점**

- 즉시 적용 가능, 추가 도구 학습 불필요
- 개발 속도 저하 없이 빠른 이터레이션 가능

**단점**

- 운영 환경에서 `update` 사용 시 예기치 않은 스키마 변경 위험
- 스키마 변경 이력 관리 불가
- 데이터 마이그레이션 불가 (컬럼 이름 변경, 데이터 변환 등)

## 3.1.4. 선택한 해결 방안

```yml
# application.yml
spring:
  jpa:
    hibernate:
      ddl-auto: validate
```

```yml
# application-dev.yml
spring:
  jpa:
    hibernate:
      ddl-auto: create-drop
```

**작업 결과**
[PR](https://github.com/100-hours-a-week/11-team-service-cloud/pull/6)

**선택 근거**

현재 MVP 개발 단계에서는 빠른 기능 개발과 검증이 최우선 과제입니다. 스키마 변경이 빈번하게 발생하는 상황에서 매번 마이그레이션 스크립트를 작성하는 것은 개발 속도를 저하시킵니다. 프로필 분리 방식은 즉시 적용 가능하며, 추가 학습 비용 없이 당면한 문제를 해결할 수 있습니다.


## 3.1.5. 향후 개선 계획

MVP 이후 단계에서는 다음과 같은 개선을 진행할 예정입니다.

1. **Flyway 도입**: 스키마 변경 이력을 버전 관리하여 안전한 배포 보장
2. **프로덕션 환경 `ddl-auto: none` 전환**: Hibernate의 자동 스키마 변경을 완전히 비활성화하고 마이그레이션 도구로만 스키마 관리