본 문서는 CI와 CD 작업의 전체 흐름도, 프론트엔드, 백엔드, 인공지능 각 레포지토리의 파이프라인 다이어그램, 그리고 구현 코드로 구성됩니다. 


# 1. CI 파이프라인

사용하는 CI 도구는 Github Actions로, 깃헙 레포지토리에 PR이 생성되는 때를 트리거 시점으로 하여 CI가 구동됩니다.

빌드, 단위/통합 테스트, 정적 분석의 일련의 과정을 거친 후 빌드 산출물/코드 스냅샷이 S3에 저장, 아카이빙됩니다. 

<br>

**CI 전체 파이프라인 다이어그램 (구현 전)**

<img width="700" alt="ci-cd drawio_1" src="https://github.com/user-attachments/assets/7f5c1d75-195f-4682-944c-0b4097417a8a" /><br>

**CI 전체 파이프라인 다이어그램 (구현 후)**

<img width="700" alt="ci-cd-ci drawio_1" src="https://github.com/user-attachments/assets/4c5419e5-d495-40f2-a254-6f53e88f9ac4" /><br>

<br>

## 1.1 배포방식을 통일화 하기 위한 아티팩트 저장소 변경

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

## 1.2 CI 파이프라인 구현

### 1.2.1 Frontend

**CI 파이프라인 다이어그램**

<img width="600" src="https://github.com/user-attachments/assets/0fb9e495-5aa3-4b2e-bba7-06db55bdc4ad" />

**CI Workflow**

[**ci.yml 소스코드**](https://github.com/100-hours-a-week/11-team-service-cloud/blob/develop/ci-cd/frontend/ci.yml)

### 1.2.2 backend

**CI 파이프라인 다이어그램**

<img width="600" src
="https://github.com/user-attachments/assets/927e7b56-54ce-4637-a500-cbc1270c6f42" />

**CI Workflow**

[**ci.yml 소스코드**](https://github.com/100-hours-a-week/11-team-service-cloud/blob/develop/ci-cd/backend/ci.yml)

### 1.2.3 Ai

**CI 파이프라인 다이어그램**

<img width="600" src
="https://github.com/user-attachments/assets/600660f8-012f-48b6-9a86-ca29d76e22b8" />

**CI Workflow**

[**ci.yml 소스코드**](https://github.com/100-hours-a-week/11-team-service-cloud/blob/develop/ci-cd/ai/ci.yml)


# 2. CD 파이프라인

**CD 전체 파이프라인 다이어그램**

<img width="600" src
="https://github.com/user-attachments/assets/10ce0c66-1265-4ac1-b853-0990707ef09c" />