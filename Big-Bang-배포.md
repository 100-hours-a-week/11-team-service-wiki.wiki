클라우드 1단계 설계 위키 페이지 입니다.

---

## 1. 도입 배경 및 한계 분석

### 1-1. 도입 배경

**1. 서비스 상황**
- 스타트업 초기 단계, MVP 출시까지 2주 남음
- 디스콰이엇 공개를 통한 외부 테스트 및 피드백 수집 목적
- 디스콰이엇 포스트 등록 후 예상 클릭 수 기반 추산 DAU 30명, 동시접속자 최대 10명 수준의 소규모 트래픽
   - 등록된 포스트들을 확인해 본 결과 각각 4일 간 약 190명 그리고 6일 간 약 260 조회수를 보여, 하루에 약 40-50명 정도가 포스트를 통해 서비스를 조회하는 것을 확인했다.
   - 또한 서비스를 이용할 타겟층을 대상으로 홍보하는 것이 아닌 테스트 유저 유치를 목적으로 디스콰이엇에 출시할 예정이기에, 2주간 예상 클릭 수 600명 중 서비스에 접속해 직접 사용해 볼 인원은 5명 미만으로 예상했다. 
   - 이를 기반으로 DAU를 최대 30명 정도로 추산했다. 

<div align="center">
     <img width="500" alt="Group_1" src="https://github.com/user-attachments/assets/ac517fa6-a248-46f0-9231-82e580ce6190" />
</div>

**2. 클라우드 도입 이유**
- **서버 리소스 부족**: 24시간 서버 가동을 위해 클라우드 도입
- **확장성에 대한 고려**: 향후 트래픽 증가에 따른 인프라 확장에 대한 대비 
- **개발, 운영 환경 분리**: 개발 환경과 프로덕션 환경의 분리

**3. AWS 사용 이유**
- **기존 기술 스택 활용**: AWS 경험이 있는 팀원 구성으로 학습 비용 최소화를 위해 타 클라우드 서비스 탐색 대신 AWS 사용

**3. Big Bang 배포 선택 이유**

- **빠른 구축 우선**: 2주 내 MVP 출시를 위해 복잡한 배포 파이프라인 구축보다 빠른 배포가 중요

**4. 정량적 근거**

- 예상 일일 배포량: 1~2건
- 예상 동시접속자: 최대 10명
- 2주간 예상 총 방문: 약 500회 클릭, 실사용자 5명 미만


### 1-2. 한계 및 문제점


항목 | 현재 상황 | 잠재적 문제
-- | -- | --
다운타임 | 배포 시 약 10~15분 서비스 중단 | MVP 단계에선 허용 가능하나, 사용자 증가 시 불만 발생
휴먼 에러 | 수동 명령어 입력 (git pull, 재시작 등) | 오타, 순서 실수로 장애 발생 가능
롤백 어려움 | 이전 버전 복구 절차 없음 | 배포 실패 시 복구에 추가 시간 소요
확장성 | 단일 EC2에 WS/WAS/FastAPI/DB 모두 배치 | 트래픽 증가 시 스케일 아웃 불가
배포 빈도 | 일 1~2건 수작업 가능 | 배포 빈도 증가 시 병목 발생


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
    💡
    
    git clone시 remote origin 주소는 자동으로 추가됨.
    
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
    

### 2-2. 빌드 (수동 CI)
### 필요성

- 개인 로컬에서 빌드가 된다고 해서 신뢰할 수 없음
- 서버 환경에서 빌드가 되어야 진짜 코드 통합이 완성된 것
- 소요되는 빌드 시간이 길지 않음 (t3.medium 기준 약 1분 24초 ~ 2분)
- 빌드 메모리 사용량이 많지 않음 (약 600~700MB)
- [ ]  프로젝트 폴더로 이동 및 빌드
    - 프론트엔드
        
        ```bash
        # 프론트엔드 프로젝트 디렉토리로 이동
        $ cd /home/ubuntu/frontend
        
        # 디펜던시 설치
        $ npm install
        
        # 빌드
        $ npm run build
        ```
        
    - 백엔드
        
        ```bash
        # 백엔드 프로젝트 디렉토리로 이동
        $ cd /home/ubuntu/backend
        
        # 빌드
        $ ./gradlew build
        ```
        
    - fastAPI
        
        ```bash
        # 프론트엔드 프로젝트 디렉토리로 이동
        $ cd /home/ubuntu/fastAPI
        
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
    - [ ]  빌드 파일이 생성이 되었는가?절

### 2-3. 실행 (수동 CD)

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
            

### 2-6. 재배포 시 가이드

- 프론트엔드
    
    ```bash
    # 프로젝트 디렉토리로 이동
    $ cd /home/ubuntu/frontend
    
    # git 최신화
    $ git pull
    
    # 실행 중인 어플리케이션 프로세스 종료
    $ pkill -f serve
    
    # 디펜던시 설치
    $ npm install
    
    # 빌드
    $ npm run build
    
    # 실행
    $ nohup npx serve build -l 3000 > frontend.log 2>&1 &
    
    # 실행 확인
    $ ps aux | grep serve
    
    ```
    
- 백엔드
    
    ```bash
    # 프로젝트 디렉토리로 이동
    $ cd /home/ubuntu/backend
    
    # git 최신화
    $ git pull
    
    # 실행 중인 어플리케이션 프로세스 종료
    $ pkill -f ${jar 파일 명}.jar
    
    # 빌드
    $ ./gradlew build
    
    # 실행 
    $ nohup java -jar build/libs/${프로젝트 명}.jar > backend.log 2>&1 &
    
    # 실행 확인
    $ ps aux | grep java
    ```
    
- fastAPI
    
    ```bash
    # 프론트엔드 프로젝트 디렉토리로 이동
    $ cd /home/ubuntu/fastAPI
    
    # 실행 중인 어플리케이션 프로세스 종료
    $ sudo kill -9 $(sudo lsof -t -i :8000)
    
    # git 최신화
    $ git pull
    
    # 가상환경 실행
    $ source .venv/bin/activate
    
    # 디펜던시 설치
    $ python -m pip install --upgrade pip
    $ pip install -r requirements.txt
    
    # 서버 설치 
    $ pip install fastapi uvicorn
    
    # 실행
    $ nohup .venv/bin/uvicorn main:app --host 0.0.0.0 --port 8000 > fastapi.log 2>&1 &
    
    # 실행 확인 
    $ ps aux | grep uvicorn
    ```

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
