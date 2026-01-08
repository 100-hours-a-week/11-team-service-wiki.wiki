클라우드 1단계 설계 위키 페이지 입니다.

---

## 1. 도입 배경 및 한계 분석

### 1-1. 도입 배경

**1. 서비스 상황**

- 스타트업 초기 단계, MVP 출시까지 2주 남음
- 디스콰이엇 공개를 통한 외부 테스트 및 피드백 수집 목적
- 2주간 누적 서비스 이용자 수 600명을 목표

**2. 클라우드 도입 이유**

- **서버 리소스 부족**: 24시간 서버 가동을 위해 클라우드 도입
- **확장성에 대한 고려**: 향후 트래픽 증가에 따른 인프라 확장에 대한 대비
- **개발, 운영 환경 분리**: 개발 환경과 프로덕션 환경의 분리

**3. AWS 사용 이유**

- **MVP 일정 기반의 기술 선택**
    - 배경: <br>
      MVP 출시의 의의와 목적을 빠른 출시를 통한 테스트 유저 유치 및 피드백 수렴을 통한 프로덕트의 시장 가능성 검토로 두어 확실한 동작을 최우선으로 하며, 두 명의 클라우드 팀원 모두 AWS를 사용해 본 경험이 있는 상황이다. 
    - **빠른 구축과 검증을 위한 선택**: <br>
      설계 기간 동안 타사의 서비스들을 찾아 비교하기보다 안정적인 MVP 출시라는 목적에 더 관심을 두고 배포 프로세스를 확고히 하는 것이 더 나은 판단일 거라 생각하였으며
      2주라는 제한된 MVP 개발 기간 동안 새로운 기술 스택을 학습하는 데 시간을 투자하기보다 인프라를 빠르게 구축한 뒤 서비스가 실제 환경에서 정상적으로 동작하는지를 확실하게 검증하는 시간을 확보하는 것을 중요하게 고려하였다. 
    - **안정성 중심의 기술 의사결정**: <br>
      새로운 기술 스택을 선택할 경우 발생할 수 있는 예기치 못한 설정 오류나 트러블슈팅에 대응하기보다는, 안정성을 최우선 가치로 두고 **확실히 동작하는 배포를 완수하는 것**이 MVP 단계의 목적에 더 부합한다고 판단하였다. 이에 따라 팀원 모두가 사용 경험을 보유한 AWS를 선택하였다.
        
- **예산 제약을 고려한 합리적인 선택**: <br>
    제공되는 **AWS 사용료 100만 원 지원금**을 프로젝트 인프라 예산으로 활용할 수 있어, 이를 활용할 시 별도의 추가 비용 부담 없이 서비스 운영 환경을 구성할 수 있다. 이를 통해 AWS를 선택하는 것이 비용 관리 측면에서도 효율적인 인프라 운영을 위한 선택이라고 판단하였다.

**3. Big Bang 배포 선택 이유**

- **빠른 구축 우선**: 2주 내 MVP 출시를 위해 복잡한 배포 파이프라인 구축보다 빠른 배포가 중요
- **예상 일일 배포량**: 1~2건으로 배포 주기가 짧을 것으로 예상

**4. 예상 트래픽**

- 예상 동시접속자: 최대 10명
- 일일 접속자 (DAU): 약 30명
- 2주간 예상 총 방문: 약 600회 클릭, 실사용자 5명 미만
    
    **추산 근거**
    
    디스콰이엇에 등록된 포스트들을 분석한 결과, 4일간 약 190명, 6일간 약 260명의 조회수를 기록했다. 이를 통해 하루 평균 40~50명이 포스트를 조회하는 것을 확인했다.
    
    다만 본 서비스는 실제 타겟층 대상 홍보가 아닌 테스트 유저 모집 목적으로 디스콰이엇에 출시할 예정이다. 서비스를 직접 사용해볼 의향이 있는 테스트 유저는 제한적일 것으로 판단하여, 2주간 예상 클릭 수 600명 중 실사용자는 5명 미만으로 예상했다.
    
    이를 기반으로 DAU는 넉넉잡아 30명으로 추산했다. 동시접속자는 정확한 예측이 어렵지만, DAU 기준으로 사용 시간이 분산되어 있는 점을 고려하여 최대 10명으로 선정했다.

<div align="center">
     <img width="500" alt="Group_1" src="https://github.com/user-attachments/assets/ac517fa6-a248-46f0-9231-82e580ce6190" />
</div>

### 1-2. 한계 및 문제점

| 항목 | 현재 상황 | 잠재적 문제 |
| --- | --- | --- |
| 다운타임 | 배포 시 약 10~15분 서비스 중단 | MVP 단계에선 허용 가능하나, 사용자 증가 시 불만 발생 |
| 휴먼 에러 | 수동 명령어 입력 (git pull, 재시작 등) | 오타, 순서 실수로 장애 발생 가능 |
| 롤백 어려움 | 이전 버전 복구 절차 없음 | 배포 실패 시 복구에 추가 시간 소요 |
| 확장성 | 단일 EC2에 WS/WAS/FastAPI/DB 모두 배치 | 트래픽 증가 시 스케일 아웃 불가 |
| 배포 빈도 | 일 1~2건 수작업 가능 | 배포 빈도 증가 시 병목 발생 |


<!-- notionvc: 129a379f-58b8-4949-b828-d63ab589a3aa -->
## 2. **배포 프로세스 설계**

### INFO

배포 담당자: 클라우드 리더 (sol)

사용 도구: ssh, git

소요시간: 약 30분 소모 예상

다운타임: .

### **2-1. 첫 배포 시 환경 세팅**

- [ ]  apt 패키지 업데이트
    
    ```bash
    $ sudo apt update
    $ sudo apt upgrade 
    ```
    
- [ ]  git 설치
    
    ```bash
    $ sudo apt install git
    ```
    
- [ ]  git clone
    
    <aside>
    💡  git clone시 remote origin 주소는 자동으로 추가됨.
    
    </aside>
    
    ```bash
    # /home/ubuntu
    $ git clone ${프론트엔드 git repository} frontend
    $ git clone ${백엔드 git repository} backend
    $ git clone ${fastAPI git repository} fastAPI
    ```
    
- [ ]  Nginx 설치 및 conf 파일 작성
    
    **(추후 작성 필요)**
    
- [ ]  자바 설치
    
    **(jdk 버전 아직 미정입니다.)**
    
- [ ]  node 설치
    
    **(node 버전 아직 미정입니다.)**
    
- [ ]  파이썬 설치
    
    **(python 버전 아직 미정입니다.)**
    
- [ ]  데이터베이스 설치 및 실행
    
    **(데이터베이스는 아직 미정입니다.)**
    
    ```bash
    # MySQL 서버를 최신 버전으로 설치합니다.
    $ sudo apt install mysql-server -y
    
    # 시스템이 재시작 됐을 때 자동으로 mysql이 실행되도록 합니다.
    $ sudo systemctl enable mysql
    
    # MySQL이 실행되도록 합니다.
    $ sudo systemctl start mysql
    
    # MySQL CLI에 root계정으로 접속합니다.
    $ sudo mysql -u root
    ```
    
- [ ]  데이터베이스 초기 세팅
    
    **(데이터베이스는 아직 미정입니다.)**
    
    ```sql
    # MySQL 초기 암호를 설정합니다.
    alter user 'root'@'localhost' identified with mysql_native_password by 'Qwerty123456!';
    FLUSH PRIVILEGES;
    
    # DB(스키마)를 생성합니다.
    CREATE DATABASE 스키마이름
    ```
    
- [ ]  환경 변수 파일 작성 및 등록
    
    ```bash
    # /home/ubuntu/.env
    
    $ cd /home/ubuntu
    $ cat << 'EOF' > .env
    export DB_HOST=localhost
    export DB_PORT=5432
    EOF
    
    # 환경변수 적용
    # 서버 세션 재접속시 환경변수를 다시 적용해야 함.
    $ set -a
    $ source .env
    $ set +a
    ```
    

### 2-2. 빌드 (수동 통합)

필요성

1. 서버 환경 기준으로 빌드 성공여부가 중요함
- 개발자마다 로컬 환경(JDK, Gradle 버전 등)이 달라 빌드 결과가 다를 수 있음
- 서버에서 빌드 성공해야 코드 통합이 완료된 것으로 판단
- 실제로 JDK 버전 불일치로 빌드 실패를 경험

2. 서버 빌드 비용이 크지 않음
- 빌드 시간: t3.medium 기준 약 1분 24초 ~ 2분
- 메모리 사용량: 약 600~700MB
- 서비스 운영에 부담되지 않는 수준이라 판단

빌드 진행
<img width="1690" height="608" alt="image" src="https://github.com/user-attachments/assets/efbcdcd9-5e99-4c6f-af44-ece3243744be" />

빌드 완료
<img width="1690" height="608" alt="image" src="https://github.com/user-attachments/assets/2ca17a29-87ab-4279-a501-35b239bf039e" />


- [ ]  프로젝트 폴더로 이동 및 빌드
    - 프론트엔드
        
        ```bash
        # 프론트엔드 프로젝트 디렉토리로 이동
        $ cd /home/ubuntu/frontend
        
        # git 최신화 
        $ git pull
        
        # 디펜던시 설치
        $ npm install
        
        # 빌드
        $ npm run build
        ```
        
    - 백엔드
        
        ```bash
        # 백엔드 프로젝트 디렉토리로 이동
        $ cd /home/ubuntu/backend
        
        # git 최신화 
        $ git pull
        
        # 빌드
        $ ./gradlew build
        ```
        
    - fastAPI
        
        ```bash
        # 프론트엔드 프로젝트 디렉토리로 이동
        $ cd /home/ubuntu/fastAPI
        
        # git 최신화 
        $ git pull
        
        # 가상 환경 생성
        $ python3 -m venv .venv
        
        # 가상환경 실행
        $ source .venv/bin/activate
        
        # 디펜던시 설치
        $ python -m pip install --upgrade pip
        $ pip install -r requirements.txt
        
        # 서버 설치 
        $ pip install fastapi uvicorn
        ```
        
- [ ]  각 프로젝트별 빌드 성공 여부를 확인합니다.
    - [ ]  빌드 과정에서 에러가 0개인가?
    - [ ]  빌드 과정에서 경고는 10개 이하인가?
    - [ ]  빌드 파일이 생성이 되었는가?

### 2-3. 실행 (수동 배포)

- [ ]  실행 및 실행 확인
    - 프론트엔드
        
        ```bash
        # 프론트엔드 프로젝트 디렉토리로 이동
        $ cd /home/ubuntu/frontend
        
        # 실행
        $ nohup npx serve build -l 3000 > frontend.log 2>&1 &
        
        # 실행 확인
        $ ps aux | grep serve
        ```
        
    - 백엔드
        
        ```bash
        # 백엔드 프로젝트 디렉토리로 이동
        $ cd /home/ubuntu/backend
        
        # 실행
        $ nohup java -jar build/libs/${프로젝트 명}.jar > backend.log 2>&1 &
        
        # 실행 확인
        $ ps aux | grep java
        ```
        
    - fastAPI
        
        ```bash
        # 프론트엔드 프로젝트 디렉토리로 이동
        $ cd /home/ubuntu/fastAPI
        
        # 실행
        $ nohup .venv/bin/uvicorn main:app --host 0.0.0.0 --port 8000 > fastapi.log 2>&1 &
        
        # 실행 확인 
        $ ps aux | grep uvicorn
        ```
        

### 2-4. 서버 응답 확인

- [ ]  서버 응답 확인
- 백엔드
    
    ```bash
    # 내부에서 루프백 주소로 서버 응답 확인
    $ curl http://localhost:8080/api/health
    ```
    
    혹은
    
    ```bash
    # 외부에서 도메인 주소로 서버 응답 확인
    $ curl http://${도메인 주소}:8080/api/health
    ```
    
- 프론트엔드
    
    ```bash
    # 내부에서 루프백 주소로 서버 응답 확인
    $ curl http://localhost:3000/health
    ```
    
    혹은
    
    ```bash
    # 외부에서 도메인 주소로 서버 응답 확인
    $ curl http://${도메인 주소}:3000/health
    ```
    
- fastAPI
    
    ```bash
    # 내부에서 루프백 주소로 서버 응답 확인
    $ curl http://localhost:8000/api/health
    ```
    
    혹은
    
    ```bash
    # 외부에서 도메인 주소로 서버 응답 확인
    $ curl http://${도메인 주소}:8000/api/health
    ```
    

### 2-5. 트러블 슈팅

- 어플리케이션 프로세스가 종료되어 ps 명령어 사용 결과 프로세스가 뜨지 않는 경우
    1. 로그 확인
        
        ```bash
        $ tail -n 100 ${frontend | backend | fastapi}.log
        ```
        
    2. 에러 원인 파악 및 해결
        1. DB 관련 에러인 경우 예)“Connection refused.”
            - DB 기동 확인 및 기동하지 않은 상태일 경우 DB 기동 후 백엔드 재기동
                
                ```bash
                $ sudo systemctl start mysql
                $ nohup java -jar build/libs/${프로젝트 명}.jar > backend.log 2>&1 &
                ```
                
        2. 환경변수 설정 에러인 경우 
            - 환경 변수가 로드되는지 확인
                
                ```bash
                echo ${환경변수 이름}
                ```
                
                - 로드되지 않을 경우 환경변수 등록 확인 및 등록
                    
                    ```bash
                    $ set -a
                    $ source .env
                    $ set +a
                    ```
                    
                - 어플리케이션 재시동(실행 명령어는 2-3. 실행 파트 참고)
        
        c. 포트 바인딩 에러인 경우 예)”Address already in use.”
        
        - 포트가 이미 쓰이고 있는지 확인
            
            ```bash
            $ sudo lsof -i :${3000 | 8080 | 8000}
            ```
            
        - 쓰이고 있다면 프로세스 종료 및 어플리케이션 재시동(실행 명령어는 2-3. 실행 파트 참고)
            
            ```bash
            $ kill -15 <PID>  
            $ nohup ... > ${frontend | backend | fastapi}.log 2>&1 &
            ```
            

### 2-6. 신규 버전 배포 시 가이드

1. 아래 명령어를 사용해 실행 중인 어플리케이션 프로세스를 종료
    - 프론트엔드
        
        ```bash
        # 실행 중인 어플리케이션 프로세스 종료
        $ pkill -f serve
        ```
        
    - 백엔드
        
        ```bash
        # 실행 중인 어플리케이션 프로세스 종료
        $ pkill -f ${jar 파일 명}.jar
        ```
        
    - fastAPI
        
        ```bash
        # 실행 중인 어플리케이션 프로세스 종료
        $ sudo kill -9 $(sudo lsof -t -i :8000)
        ```
        
2. `2-2. 빌드` , `2-3. 실행` `2-4. 서버 응답 확인` 을 순차적으로 수행하고 에러 발생 시 `2-5. 트러블 슈팅` 을 참고해 해결

## 3. EC2 인스턴스 타입 선정 기준 (T2 / T3, micro / small / medium)

### 3-1. 인스턴스 타입 선정 배경

- Backend: Spring Boot
- Database: MySQL
- Frontend: React(JS)
- FastAPI

### 3-2. micro / small 선택 근거

경험에 의한 판단으로 micro 대신 최소 small 이상의 인스턴스 사용으로의 결정

- t2.micro 환경에서
    - Spring Boot와 MySQL만 실행해도 메모리 여유가 매우 제한적

### 3-3. small / medium 선택 근거

### 판단 기준 값의 모호성

- small과 medium의 선택은 CPU보다 메모리 용량 차이의 영향이 큼
- 현 시점에서는 다음 요소들이 확정되지 않음
    - 실제 트래픽 규모
    - 동시 요청 수

### 선택 전략

- 초기에는 small 인스턴스로 시작
- 실제 서비스 실행 후 다음 지표를 기준으로 확장 여부를 판단
    - 메모리 사용률
    - 응답 지연 여부

### 3-4. T2와 T3 계열 선택 근거

### 계열별 특성 비교

| 계열 | vCPU | 특성 |
| --- | --- | --- |
| T2 | 1 | 단일 vCPU 기반 처리 |
| T3 | 2 | 멀티스레드 및 동시 처리에 유리 |

### T3 선택 이유

- 프론트엔드, 백엔드, fastapi, MySQL을 모두 한 인스턴스에서 가동을 시키기에 최악의 경우 부하가 겹칠 수 있다. 이때를 대비하여 안정성을 생각해 t2보다는 t3를 선택하는 것이 안전하다.

따라서 본 서비스 특성상

단일 vCPU 기반의 T2보다 두 개의 vCPU를 사용하는 T3 계열이 더 적합하다고 판단한다.

### 3-5. 종합 판단

- Spring Boot와 MySQL 실행으로 small 이상의 사양 필요
- 프론트엔드, 백엔드, fastapi, MySQL 감당을 위해 t2보다는 t3 선택하는 것이 안전

## 4. 구성도 및 명세 작성
<img width="700" alt="제목 없는 다이어그램 drawio (3)" src="https://github.com/user-attachments/assets/175ced0d-a6e1-40f1-87a2-d7036055859f" />
