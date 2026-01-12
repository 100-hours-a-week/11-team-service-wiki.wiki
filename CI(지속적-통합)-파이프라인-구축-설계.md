### 1. 도입 배경 및 도구 선택

### 1-1. CI(지속적 통합) 도입 배경 및 목적

1. **잠재 에러 조기 발견 및 조치**: 빌드, 테스트 수행을 통한 에러 사항 검토 및 수정
2. **코드의 일관성 및 품질 향상**: 정적 코드 분석을 통한 컨벤션 준수 여부 확인 및 수정
3. **테스트 수행 시간 절감**: 테스트 방식의 수동에서 자동으로의 전환으로 수행 시간 단축
4. **프로덕션 환경 보호**: 빌드/테스트 실패한 코드가 배포되지 않도록 사전 차단

### 1-2. CI 도구 결정

- 사용할 도구: **github actions**
- **github actions 사용의 이유**

최고의 CI툴을 소개하는 6개의 아티클을 분석한 결과, 4회 이상 언급된 툴들(Jenkins, Circle CI, Github Actions, Gitlab CI/CD, Travis CI, Azure DevOps)을 대상으로 각각의 특징을 비교, 분석해보았습니다. 

```bash
Jenkins
- 많은 플러그인으로 높은 확장성과 높은 맞춤화
- 큰 생태계와 강력한 커뮤니티
- 초기 설정이 복잡함
- 직접 전용 서버를 구축하고 유지 관리해야 한다. 
- 대기업들은 일반적으로 복잡한 빌드 파이프라인을 처리하고 레거시 시스템과 통합할 때 Jenkins를 선택한다.

CircleCI
- 무료 플랜에 재한이 있다. 제한된 리소스 사용 프리티어 제공. 사용량 기반 과금
- 빠른 빌드 속도
- 훌륭한 도커 지원 
- SSH와 로컬 빌드를 통한 간편한 디버깅
- 빌드 성능 측정을 위한 분석 제공
- 덜 상세한 축에 속하는 문서화
- msa에 집중하는 팀이나 docker를 대거 배포하는 팀에 적합.

GitHub Actions
- github과의 강력한 통합 제공.3
- 퍼블릭 레포지토리는 무료, 프라이빗 레포지토리는 유료
- matrix 빌드로 여러 개의 버전 플랫폼에서 동시에 빌드 가능
- 풍부한 마켓플레이스 도구들, 액션의 재사용성이 강함
- YAML 기반의 파이프라인 설정으로 가독성이 높고 이해하기 쉬운 CI 파이프라인 구성 가능 

GitLab CI/CD
- gitlab과의 통합이 용이.
- 배우기 쉬운 UX
- 퍼블릭 레포지토리는 무료, 프라이빗 레포지토리는 유료
- 컨테이너 레지스트리를 제공
- YAML 기반의 파이프라인 설정으로 가독성이 높고 이해하기 쉬운 CI 파이프라인 구성 가능 
- Jenkins에 비해 플러그인과 문서양이 적다.

Travis CI
- 설정이 매우 간단해 진입장벽이 낮다
- 여러 프로그래밍 언어를 지원
- 크레딧이 주어지나 무료 기능이 적어 금액을 지불하고 운영해야 한다. 
- 퍼블릭 레포지토리는 무료, 프라이빗 레포지토리는 유료

Azure DevOps
- Microsoft 생태계에 깊게 내재된 조직에 강력한 도구
- 내장 프로젝트 관리 기능 포함 
- Azure 서비스와의 통합 용이
- 다양한 언어 및 환경 지원 
- Github 및 외부 레포지토리 연동 가능 
- 신규 사용자에게는 압도적으로 느껴질 수 있음
- 초기 설정이 복잡 
- 무료 기능은 제한적임
```

현재 팀의 상황은 github을 활용해 작업하며 CI 요구사항은 복잡하지 않은 규모이고 MVP 단계의 목표를 빠른 도입과 안정적인 CI 동작으로 세운 상황입니다. 이러한 팀 상황을 고려하여 판단 항목을 github과의 연동, 통합 용이성, 규모 적합성, 러닝커브, 성능으로 세우고 5가지 항목에 대한 우수성, 적합성을 비교해 보았습니다.

|  | Jenkins | CircleCI | GithubActions | Gitlab CI | Travis CI | Azure |
| --- | --- | --- | --- | --- | --- | --- |
| github 과의 연동, 통합 용이성 | 보통 | 보통 | 우수 | 보통 | 보통 | 보통 |
| 규모 적합성 | 보통 | 보통 | 우수 | 우수 | 보통 | 보통 |
| 러닝 커브 | 높음 | 보통 | 낮음(yaml 기반) | 낮음(yaml 기반) | 매우 낮음 | 높음 |
| 성능 | 보통 | 높음(빠른 빌드) | 높음(병렬 실행) | 보통 | 보통 | 보통 |

그 결과 Github Actions는 Github 기반 협업 환경과의 높은 통합성, MVP 목표와 규모에 맞는 기능의 범위, 낮은 러닝 커브 그리고 현재 요구사항을 충족할 수 있는 충분한 성능 등 여러 측면에서 가장 현재 팀 상황에 적합한 서비스임을 확인할 수 있었습니다. 이에 따라 결과적으로 Github Actions를 채택해 사용하기로 결정했습니다. 

참고 아티클

- https://spacelift.io/blog/ci-cd-tools
- https://orca.security/resources/blog/top-10-ci-cd-tools-devops/
- https://northflank.com/blog/best-ci-cd-tools
- https://startupstash.com/continuous-integration-tools/
- https://dev.to/cicube/top-11-cicd-tools-for-2024-1bll
- https://www.atlassian.com/ko/continuous-delivery/continuous-integration/tools

## 2. 파이프라인 설계

### 2-1. 파이프라인 구성 배경 - 단계별 필요성 및 목적

- **빌드(테스트 제외)**
    - 일관되고 정리된 환경에서의 빌드 테스트로 코드 통합 성공 여부 확인 및 에러 해결
    - 테스트를 위한 선행 단계
- **테스트**
    - 병합 전 업데이트된 소스 코드의 정상 동작 확인 및 수정
    - 기존 코드와의 병합 후 코드의 정상 동작 확인 및 수정
- **정적 분석**
    - 유지보수성 증대를 위한 코드 품질 검사 및 향상
       - 버그가 발생 가능 코드 발견
       - 코드 컨벤션 위반 여부 확인
       - 오타 검토
       - 미사용 코드 발견
       - 잠재적 보안 취약점 발견
- **산출물 저장**
    - 버전 다운그레이드 시 빠른 롤백 목적
    - 빌드 환경 소실 대비 (의존성 폐기 등)

     **팀 내 논의:**
      현실적으로 우리 팀 상황에서 필수적이지는 않다고 판단했다.

### 2-2. 파이프라인 구성 및 명세

- 빌드(Build)
    
    (표1) 빌드 단계 명세

    | 구분 | 내용 |
    | --- | --- |
    | **수행 조건** | main, release, develop 브랜치로의 PR 생성 시 수행 |
    | **입력 (Input)** | **PR 또는 커밋된 소스 코드**<br>- 프론트엔드: `app/frontend/**`<br>- 백엔드: `app/backend/**`<br><br>**의존성 정의 파일**<br>- 프론트엔드: `package.json`, `package-lock.json`<br>- 백엔드: `build.gradle`, `settings.gradle`<br><br>**실행 환경**<br>- 프론트엔드: Node.js (LTS)<br>- 백엔드: Java (JDK 17+) |
    | **처리 (Process)** | **프론트엔드 빌드**<br>- npm 명령어로 Vite 실행<br>- `npm run build`<br><br>**백엔드 빌드 (테스트 제외)**<br>- Gradle 명령어로 빌드<br>- `./gradlew build -x test` |
    | **출력 (Output)** | - 프론트엔드 산출물: `dist/**`<br>- 백엔드 산출물: `build/libs/*.jar`<br>- 공통: GitHub Actions Workflow 로그 |
    | **실패 조건** | - 빌드 실패<br>- 결과물 미생성<br>- 빌드 시간 5분 초과 |

- 테스트(Test)
    
    (표2) 테스트 단계 명세
    
    | 구분 | 내용 |
    | --- | --- |
    | **수행 조건** | feature 브랜치에 커밋 시 단위 테스트 수행<br>main, release, develop 브랜치로의 PR 생성 시 통합 테스트 수행 |
    | **입력 (Input)** | **애플리케이션 코드**<br>- 프론트엔드: `app/frontend/src/**`<br>- 백엔드: `app/backend/src/main/**`<br><br>**테스트 코드**<br>- 백엔드 단위 테스트: `app/backend/src/test/**`<br>- 백엔드 통합 테스트: `app/backend/src/integrationTest/**`<br><br>**테스트 설정 및 커버리지 임계값 (`COVERAGE_MIN`)**<br>- 커버리지 정책은 표3(커버리지 정책 단계별 적용) 참고 |
    | **처리 (Process)** | **프론트엔드**<br>- npm 명령어로 Jest 실행<br>- `npm test`<br><br>**백엔드**<br>- Gradle 명령어 사용, JUnit 기반 테스트 수행<br>- Gradle `test`, `integrationTest` 태스크 사용<br>- 단위 테스트: `./gradlew test`<br>- 통합 테스트: `./gradlew integrationTest`<br>- 커버리지 측정 및 검증:<br>`./gradlew test jacocoTestReport jacocoTestCoverageVerification -PCOVERAGE_MIN=0.0` |
    | **출력 (Output)** | **프론트엔드**<br>- 테스트 결과 및 커버리지 리포트: `app/frontend/coverage/**`<br><br>**백엔드**<br>- 테스트 결과 리포트 (JUnit XML)<br>&nbsp;&nbsp;- `app/backend/build/test-results/**`<br>&nbsp;&nbsp;- `app/backend/build/reports/tests/**` (HTML)<br><br>- 커버리지 리포트 (JaCoCo HTML)<br>&nbsp;&nbsp;- `app/backend/build/reports/jacoco/test/html/**`<br><br>**공통**<br>- 실패 시 테스트 실패 로그 및 스택트레이스 |
    | **실패 조건** | - 테스트 실패<br>- 커버리지 검증 실패 (임계값 적용 시) |




    
    (표3) 커버리지 정책 단계별 적용
    
    | 단계 | COVERAGE_MIN | 목적 | 머지 조건 |
    | --- | --- | --- | --- |
    | MVP(1차 출시) | 0.0 | 커버리지 측정 및 가시화 | 미적용 |
    | 안정화 단계 | 0.5 | 기본 품질 확보 | 미달 시 머지 불가 |
    | 고도화 단계 | 0.8 | 품질 게이트 강화 | 미달 시 머지 불가 |

- 정적 분석(Static Analysis)
    - 도구 선택 근거:
        
        (표4) PMD/CheckStyle, SonarQube/SonarCloud 비교
        
        | 구분 | PMD / CheckStyle | Sonar (SonarQube / SonarCloud) |
        | --- | --- | --- |
        | 도구 성격 | 개별 규칙 기반 정적 분석 도구 | 정적 분석 결과를 통합 관리하는 품질 관리 플랫폼 |
        | 분석 결과 표현 | 경고 로그 중심 출력 | Bug, Code Smell, 보안 이슈 등 유형별 구조화된 결과 제공 |
        | 분석 결과 활용성 | 문제 맥락 파악 및 개선 가이드 제공에 한계 | 문제 원인, 위험 요소, 개선 방법에 대한 설명 제공 |
        | 품질 관리 관점 | 단발성 분석 도구 | 대시보드 기반 지속적 품질 흐름 관리 |
        | CI 파이프라인 적합성 | 보조 도구로 활용 | PR 기반 품질 검증 및 merge 제어에 적합 |
        
        (표5) SonarQube, SonarCloud 비교
        
        | 구분 | SonarQube | SonarCloud |
        | --- | --- | --- |
        | 서버 구축 | 필요 | 불필요 |
        | 운영 부담 | 높음 | 낮음 |
        | GitHub 연동 | 별도 설정 필요 | 기본 제공 |
        | 프로젝트 규모 적합성 | 중·대규모 프로젝트에 적합 | 소·중규모 프로젝트에 적합 |
        | 본 과제 적합성 | 상대적으로 낮음 | 상대적으로 높음 |
        - 비교 분석 결과 PMD/CheckStyle보다는 Sonar 계열 서비스를, Sonar 계열 서비스 중에서도 Sonar Cloud가 본 프로젝트에 가장 적합하다는 판단을 하여 이를 사용하기로 결정

    (표6) 정적 분석 단계 명세
    
    | 구분 | 내용 |
    | --- | --- |
    | **수행 조건** | main, release, develop 브랜치로의 PR 생성 시 |
    | **입력 (Input)** | 소스 코드<br>정적 분석 규칙 설정 파일<br>- 프론트엔드: `.eslintrc`, `.prettierrc`<br>- 백엔드: `sonar-project.properties` |
    | **처리 (Process)** | - 프론트엔드: ESLint, Prettier 실행<br>- 백엔드: SonarCloud 분석 |
    | **출력 (Output)** | - 프론트엔드: 린트/포맷 검사 결과<br>- 백엔드: SonarCloud 분석 리포트 (URL)<br>※ 코드 스멜, 버그, 취약점, 커버리지 포함 |
    | **실패 조건** | - 분석 도중 실행 오류 발생 시 실패<br>- Warning 발생은 허용하며 머지 차단 조건은 아님 |

- 산출물 저장
    
    (표7) 산출물 저장 단계 명세
    
    | 구분 | 내용 |
    | --- | --- |
    | **수행 조건** |  - main, release, develop 브랜치로의 PR 생성 후<br> - 빌드, 테스트, 정적 분석을 모두 통과한 경우 |
    | **입력 (Input)** | Build, Test, Static Analysis 단계를 모두 통과한 산출물 |
    | **처리 (Process)** | - GitHub Actions Artifact 업로드<br>- 저장 위치 및 보관 기간은 표8 참고 |
    | **출력 (Output)** | GitHub Actions → Workflow Run → Artifacts에 저장된 산출물 |
    | **저장 대상** | - 프론트엔드: `dist/**` (zip)<br>- 백엔드: `build/libs/*.jar` |

    
    (표8) 산출물 보관 정책
    
    | 브랜치 | 산출물 목적 | 저장 위치 | 보관 기간 |
    | --- | --- | --- | --- |
    | main | 정식 릴리즈, 장기 아카이빙 | S3 | 장기 보관 |
    | release | QA 및 롤백 대응 | GitHub Actions Artifacts | 30일<br>※ 프로젝트 특성상 1일 주기 업데이트로 장기 보관 불필요 |
    | develop | 개발 중간 산출물 | GitHub Actions Artifacts | 90일 |

     ※ main 브랜치 산출물은 정식 릴리즈 자산으로 간주하며, GitHub Actions Artifacts의 보관 정책 한계를 고려해 장기 보관이 가능한 S3에 저장한다.

     ※ 모든 단계에서 ci 실패 시 레포지토리의 커밋 목록 및 actions 탭에서 경과를 실시간으로 확인이 가능하며 실패 시 메일로 결과를 수신 받아 빠른 대응이 가능하다.
### 2-3. 파이프라인 다이어그램

- 프론트엔드
    
<img width="500" alt="CI 파이프라인 drawio" src="https://github.com/user-attachments/assets/9c741947-a0be-495d-8c7a-c9250e801677" />
    
- 백엔드
    
<img width="500"  alt="CI 파이프라인 drawio 복사본" src="https://github.com/user-attachments/assets/9ea8dd58-cebc-4484-885f-f316f89fbd29" />
