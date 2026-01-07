## **CI(지속적 통합) 파이프라인 구축 설계**

### 1. 도입 배경 및 도구 선택

1-1. CI(지속적 통합) 도입 배경 및 목적

1. 잠재 에러 조기 발견 및 조치: 빌드, 테스트 수행을 통한 에러 사항 검토 및 수정
2. 코드의 일관성 및 품질 향상: 정적 코드 분석을 통한 컨벤션 준수 여부 확인 및 수정
3. 테스트 수행 시간 절감: 테스트 방식의 수동에서 자동으로의 전환으로 수행 시간 단축
4. 프로덕션 환경 보호: 운영 환경으로의 배포 전 발생 가능한 처리

1-2. CI 도구 결정

- 사용할 도구: github actions
- github actions 사용의 이유
    1. 빠른 도입 가능성: 두 팀원에게 모두 익숙한 스택으로 빠른 배포를 목적으로 하는 1차 출시 적용에 적합 
    2. 연계 용이성: 팀이 사용하는 github에서 사용되어 별도의 연동 단계 필요 없이 간단하고 빠르게 구축 가능
    3. 규모의 적합성: 복잡한 로직 혹은 다양한 플러그인을 필요로 하지 않는 규모의 프로젝트로 타 도구의 확장 기능없이 Github Actions만으로도 충분. 

## 2. 파이프라인 설계

2-1. 파이프라인 구성 개요 - 각 단계의 필요성 및 목적

- 빌드(테스트 제외)
    - 일관되고 정리된 환경에서의 빌드 테스트로 코드 통합 성공 여부 확인 및 에러 해결
    - 테스트를 위한 선행 단계
- 테스트
    - 병합 전 업데이트된 소스 코드의 정상 동작 확인 및 수정
    - 기존 코드와의 병합 후 코드의 정상 동작 확인 및 수정
- 정적 분석
    - 유지보수성 증대를 위한 코드 품질 검사 및 향상
- 산출물 저장
    - 버전 다운그레이드 시 빠른 롤백을 목적으로 저장

2-2. 파이프라인 구성 및 명세

- 빌드(테스트 제외)
    - 수행 조건: main, release, develop 브랜치로의 pr 생성 시 수행
    - 성공 조건:
        - 결과물 생성 여부: 결과물 미생성 시 실패 처리
        - 빌드 시간 제한: 소요 시간 5분 초과 시 실패 처리
        - 의존성 설치 성공 여부: npm install, gradle build 성공
    - 사용 도구 및 명령어
        - 프론트엔드: npm 명령어로 vite 실행
            
            ```bash
            $ npm run build
            ```
            
        - 백엔드: gradle 명령어로 빌드
            
            ```bash
            $ ./gradlew build -x test
            ```
            
- 테스트
    - 수행 조건:
        - feature 브랜치에 커밋 시 단위 테스트 수행
        - main, release, develop 브랜치로의 pr 생성 시 통합 테스트 수행
    - 성공 조건:
        - MVP (1차 출시)의 경우 성공 기준치로서의 테스트 커버리지 조건 생략, 테스트 커버리지 값 확인에 의의
        - 이후 성공 기준치 %를 50, 80으로 올려 머지 조건 수립
    - 사용 도구 및 명령어:
        - 프론트엔드: npm이 명령어로 jest 실행
            
            ```bash
            $ npm test 
            ```
            
        - 백엔드: gradle 명령어로 테스트
            
            ```bash
            $ ./gradlew test
            ```
            
            ```bash
            $ ./gradlew integrationTest
            ```
            
            - 테스트 커버리지 확인을 위한 jacoco 사용
                
                ```bash
                $ ./gradlew test jacocoTestReport jacocoTestCoverageVerification -PCOVERAGE_MIN=0.0
                ```
                
- 정적 분석
    - 수행 조건: main, release, develop 브랜치로의 pr 생성 시
    - 성공 조건:
        - warning 발생에도 머지는 가능하나 수정 지향
    - 사용 도구:
        - 프론트엔드
            - eslint, prettier
            - 프론트엔드의 표준화된 정적 분석 도구
        - 백엔드
            - sonar cloud
            - PMD, CheckStyle, SonarQube, SonarCloud 비교 페이지(하위 페이지 생성)
- 산출물 저장
    - 수행 조건: main, release, develop 브랜치로의 pr 생성 및 빌드, 테스트, 정적 분석 통과 시 수행
    - 저장 조건:
        1. main에 올라온 pr 빌드 생성물: 정식 릴리즈 버전으로, 아카이빙을 목적으로 장기 보관
        2. QA 시기 release 브랜치에 올라온 pr 빌드 생성물: 롤백 시 사용될 소스로  Github에 30일 보관 → 프로젝트 계획 상 1일 주기로 업데이트 되기에 더 오랜 시간 동안의 보관은 불필요할 것으로 보임
        3. 개발 시기에 develop 브랜치에 올라온 pr 빌드 생성물: Github에 90일 보관

2-3. 파이프라인 다이어그램

- 프론트엔드
    
<img width="740" height="1141" alt="CI 파이프라인 drawio" src="https://github.com/user-attachments/assets/25a22518-d1e4-47b1-aa7a-8aa89f608ecc" />
    
- 백엔드
    
<img width="711" height="1141" alt="CI 파이프라인 drawio 복사본" src="https://github.com/user-attachments/assets/b20717c4-7577-4c19-9046-cd69c5debbf1" />
