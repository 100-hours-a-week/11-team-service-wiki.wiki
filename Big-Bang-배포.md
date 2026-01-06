클라우드 1단계 설계 위키 페이지 입니다.

---

## 1. 도입 배경 및 한계 분석

### 1-1. 도입 배경

**1. 서비스 상황**

- 스타트업 초기 단계, MVP 출시까지 2주 남음
- 디스콰이엇 공개를 통한 외부 테스트 및 피드백 수집 목적
- 예상 DAU 30명, 동시접속자 최대 10명 수준의 소규모 트래픽

**2. AWS 사용 이유**
- **서버 리소스 부족**: 24시간 서버 가동을 위한 클라우드 도입
- **확장성에 대한 고려**: 향후 트래픽 증가에 따른 인프라 확장에 대한 대비 
- **개발, 운영 환경 분리**: 개발 환경과 프로덕션 환경의 분리
- **기존 기술 스택 활용**: AWS 경험이 있는 팀원 구성으로 학습 비용 최소화를 위해 타 클라우드 서비스 대신 AWS 사용

**3. Big Bang 배포 선택 이유**

- **빠른 구축 우선**: 2주 내 MVP 출시를 위해 복잡한 배포 파이프라인 구축보다 빠른 배포가 중요

**4. 정량적 근거**

- 예상 일일 배포량: 1~2건
- 예상 동시접속자: 최대 10명
- 2주간 예상 총 방문: 약 500회 클릭, 실사용자 5명 미만



---

### 1-2. 한계 및 문제점


항목 | 현재 상황 | 잠재적 문제
-- | -- | --
다운타임 | 배포 시 약 10~15분 서비스 중단 | MVP 단계에선 허용 가능하나, 사용자 증가 시 불만 발생
휴먼 에러 | 수동 명령어 입력 (git pull, 재시작 등) | 오타, 순서 실수로 장애 발생 가능
롤백 어려움 | 이전 버전 복구 절차 없음 | 배포 실패 시 복구에 추가 시간 소요
확장성 | 단일 EC2에 WS/WAS/FastAPI/DB 모두 배치 | 트래픽 증가 시 스케일 아웃 불가
배포 빈도 | 일 1~2건 수작업 가능 | 배포 빈도 증가 시 병목 발생


<!-- notionvc: 129a379f-58b8-4949-b828-d63ab589a3aa -->

## 2. EC2 인스턴스 결정 고려 사항
### 2-1. 인스턴스 타입 선정 배경

본 프로젝트는 다음 구성의 웹 서비스를 대상으로 한다.

- Backend: Spring Boot
- Database: MySQL
- Frontend: JavaScript
- 부가 기능: PDF 생성 및 처리 로직 포함

서비스 특성상 메모리 사용량과 CPU 순간 부하를 함께 고려해야 하며,  
단순 최소 사양이 아닌 안정적인 실행 가능 여부를 기준으로 인스턴스를 선정한다.

---

### 2-2. micro 인스턴스의 한계

### 운영 및 배포 경험 기반 판단

- t2.micro 환경에서
  - Spring Boot와 MySQL만 실행해도 메모리 여유가 매우 제한적
  - PDF 처리 로직 실행 시 메모리 부족으로 안정성 저하 발생

### 결론

- micro 인스턴스는 본 서비스 스택 기준으로 운영 안정성이 부족
- 최소 small 이상 인스턴스 사용이 필요하다고 판단

---

### 2-3. small과 medium 판단 기준

### 판단 포인트

- small과 medium의 선택은 CPU보다 메모리 용량 차이의 영향이 큼
- 현 시점에서는 다음 요소들이 확정되지 않음
  - 실제 트래픽 규모
  - 동시 요청 수
  - PDF 처리 빈도

### 선택 전략

- 초기에는 small 인스턴스로 시작
- 실제 서비스 실행 후 다음 지표를 기준으로 확장 여부를 판단
  - 메모리 사용률
  - GC 발생 빈도
  - 응답 지연 여부

사전 확정보다는 실행 기반 재선정 전략을 채택

---

### 2-4. T2와 T3 계열 선택 근거

### 계열별 특성 비교

| 계열 | vCPU | 특성 |
| ---- | ---- | ---- |
| T2   | 1    | 단일 vCPU 기반 처리 |
| T3   | 2    | 멀티스레드 및 동시 처리에 유리 |

### T3 선택 이유

- Spring Boot는 기본적으로 멀티스레드 기반 요청 처리 구조
- PDF 생성 및 처리 로직은
  - CPU 사용량이 순간적으로 증가하는 작업
  - 단일 vCPU 환경에서는 요청 지연 가능성 존재

따라서 본 서비스 특성상  
단일 vCPU 기반의 T2보다 T3 계열이 더 적합하다고 판단한다.

---

### 2-5. 최종 선정 기준 요약

- micro 인스턴스는 메모리 부족으로 부적합
- 최소 사양은 small 이상
- CPU 사용 패턴 및 동시 처리 특성상 T3 계열 우선 고려
- 인스턴스 크기 조정은 small에서 시작하여  
  실제 운영 지표를 기반으로 단계적 조정

## 3. 배포 프로세스 설계

### a. 첫 수동 배포 시 가이드

---

### INFO

배포 담당자: 클라우드 리더 (sol)

사용 도구: ssh, git

소요시간: 약 30분 소모 예상

다운타임: .

### 수행 명령어 체크리스트

---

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
    
    ```bash
    # /home/ubuntu
    $ git clone ${프론트엔드 git repository} frontend
    $ git clone ${백엔드 git repository} backend
    $ git clone ${fastAPI git repository} fastAPI
    ```
    
- [ ]  Nginx 설치 및 conf 파일 작성, 실행
    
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
    $ source .env
    ```
    
- [ ]  프로젝트 폴더로 이동 및 빌드, 실행
    - 백엔드
        
        ```bash
        # 백엔드 프로젝트 디렉토리로 이동
        $ cd /home/ubuntu/backend
        
        # 빌드
        $ ./gradlew build
        
        # 실행
        $ nohup java -jar build/libs/${프로젝트 명}.jar > backend.log 2>&1 &
        
        # 실행 확인
        ps aux | grep java
        ```
        
    - 프론트엔드
        
        ```bash
        # 프론트엔드 프로젝트 디렉토리로 이동
        $ cd /home/ubuntu/frontend
        
        # 디펜던시 설치
        $ npm install
        
        # 빌드
        $ npm run build
        
        # 실행
        $ nohup npx serve build -l 3000 > frontend.log 2>&1 &
        
        # 실행 확인
        $ ps aux | grep serve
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
        
        # 실행
        $ nohup .venv/bin/uvicorn main:app --host 0.0.0.0 --port 8000 > fastapi.log 2>&1 &
        
        ```
        

### b. 재배포 시 가이드

---

### INFO

배포 담당자: 클라우드 리더 (sol)

사용 도구: ssh, git

소요시간: 약 10분 소모 예상

다운타임: 10분 소모

### 수행 명령어 체크리스트

---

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
    
    ```

## 3. 구성도 및 명세 작성
<img width="700" alt="제목 없는 다이어그램 drawio (3)" src="https://github.com/user-attachments/assets/175ced0d-a6e1-40f1-87a2-d7036055859f" />
