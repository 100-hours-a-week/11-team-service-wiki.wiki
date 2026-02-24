# 1. 개요

## 목적

V2 클라우드 인프라 구성 적용을 위한 DB 마이그레이션 진행

## 목표

무중단 상황에서의 마이그레이션 성공 및 데이터 완벽 동기화

---

# 2. 현황 확인 및 목표 아키텍처 수립

## 2.1. 현황  분석

DB 마이그레이션 작업에 영향을 줄 요소는 데이터베이스의 크기와 작업량으로 판단했으며, Prod 환경의 해당 값을 DBeaver를 사용해 모니터링했습니다. 

### 데이터베이스 크기

<img width="930" height="628" alt="image1" src="https://github.com/user-attachments/assets/82bd0635-fef9-449d-b31e-fbbc1e6a73f7" />

데이터베이스의 크기는 현재 1.6 MB 수준으로 매우 적은 수준임을 확인할 수 있었습니다. 

### 데이터베이스 작업량

<img width="930" height="628" alt="image2" src="https://github.com/user-attachments/assets/d337f56a-4ed5-4f85-b9b7-dd32db461e0e" />

prod환경의 DB 작업량의 경우 모니터링 툴을 활용해 약 10분간 확인해본 결과 쓰기 작업이 1건도 발생하지 않는것을 확인했습니다.

### 평균 TPS

<img width="365" height="111" alt="image3" src="https://github.com/user-attachments/assets/930c67ef-fd6f-4bae-9950-e92824b5d425" />

평균 TPS 분석에 필요한 디비 실행 시간 값은 1566987 / 60 / 60 / 24 = 약 18.1 일임을 확인했습니다. 

<img width="344" height="151" alt="image4" src="https://github.com/user-attachments/assets/4bfa8fd2-8448-4296-ba46-e39c767de8fc" />

약 18.1일 간 이루어진 수정, 쓰기, 삭제 작업 수는 114,153건으로 평균 TPS 값은 

114,153 / 1,566,987 = **약 0.07 TPS (초당 쓰기 횟수)으로 도출되었습니다. 이는** 평균 1초에 0.1건도 되지 않는 정도로, 현재 서비스 이용하는 유저가 거의 없음을 알 수 있었습니다.

## 2.2. 목표 설정

평균 TPS 확인 결과 현재 서비스 사용 실유저가 거의 없다고 보아도 무방한 상태임을 확인하였지만 서비스를 1만명이 실시간으로 사용하고 있음을 가정하고 DB 마이그레이션을 진행하기로 결정했습니다. 

보다 안정적인 마이그레이션 작업을 위해 사전에 Dev 환경에 임의의 트래픽을 실시간으로 발생시키고 더미데이터를 주입하여 무중단 마이그레이션 프로세스를 검증한 뒤, prod 환경에 마이그레이션 작업을 진행하고자 합니다.

## 목표 아키텍처

하나의 인스턴스로 이루어진 빅뱅 환경에 띄워져 있는 기존의 MySQL 데이터를 새 VPC에 띄운 AWS RDS 서비스로 **무중단** 데이터베이스 마이그레이션을 성공시키는 것이 목표입니다. 

---

# 3. 사전 검증 테스트 계획 개요

## 목적 및 필요성

develop 환경을 활용하여 실제 운영 수준의 부하 상황 속에서도 마이그레이션이 정상 작동하는지 테스트를 진행

develop (V1 EC2 MySQL) → develop (V2 AWS RDS)

## 테스트 단계

1. 더미 데이터 주입 및 임의 트래픽 발생 스크립트(또는 부하 테스트 툴) 구동
2. 두 VPC 간의 네트워크 통신 및 연결성 확인
3. 마이그레이션 툴(예: Native Replication, AWS DMS) 연동 및 권한 테스트
4. 지속적인 부하 상황(Insert/Update) 하에서 CDC(실시간 변경 데이터 캡처) 지연 및 누락 여부 검증
5. 마이그레이션 완료 후 데이터 정합성(Count, 샘플링) 최종 확인

---

# 4. 마이그레이션 수행 단계

### 4.1. Develop 환경 마이그레이션 수행 단계

1. 스크립트를 통한 **지속적** 부하 주입 및 더미데이터 생성
2. VPC peering 수행
    1. 라우팅 테이블 양쪽에 서로의 CIDR 추가
    2. RDS 3306 인바운드를 EC2 VPC CIDR로 설정
3. **전체 데이터 로드 (Full Load):** develop (V1 EC2 MySQL) → develop (V2 AWS RDS) 1차 이관
    1. EC2 dump 스냅샷 생성 
        
        ```sql
        mysqldump \
        --single-transaction \
        --routines --triggers --events \
        --master-data=2 \
        --databases mydb > dump.sql 
        ```
        
    2. dump binlog 좌표 확인
        
        ```sql
        head -30 /tmp/dump.sql | grep "CHANGE MASTER\|CHANGE REPLICATION"
        ```
        
    3. RDS에 dump 복원
        
        ```sql
        mysql -h <RDS endpoint>  -u <db-username> -p < /tmp/dump.sql
        ```
        
4.  **변경분 지속 복제 (CDC):** Full Load 이후 발생하는 추가/수정/삭제 데이터를 Binlog를 통해 실시간 동기화
    1. RDS에 external master 설정 
        
        ```sql
        CALL mysql.rds_set_external_master(
        	'<EC2 private IP>',
        	3306,
        	'<repl_user>',
        	'<password>',
        	'<binlog 파일명>',
        	<binlog 포지션>
        );
        
        CALL mysql.rds_start_replication();
        ```
        
    2. 연결 상태 확인 (rds lag 값 0 확인)
        
        ```sql
        SHOW SLAVE STATUS\G
        ```
        
5.  **컷오버 (Cut-over):** 앱의 DB 연결 주소(Endpoint)를 기존 EC2에서 새 RDS로 변경하여 트래픽 전환
    1. 앱 쓰기 중단 
        1. app stop
        2. lock 설정
        
        ```sql
        flush tables with read lock
        ```
        
    2. rds lag 값 0 확인
        
        ```sql
        SHOW SLAVE STATUS\G
        ```
        
    3. 앱 DB 엔드포인트 RDS로 변경 
    4. 쓰기 개재
        1. lock 해제 
        
        ```sql
        unlock tables;
        ```
        
        ii. app start
        
6. 데이터 정합성 확인
    
    ```sql
     CALL mysql.rds_show_replication_status\G
    ```
    
    Seconds_Behind_Master: 0 확인
    
7. 복제 중단
    
    ```sql
    CALL mysql.rds_stop_replication();
    CALL mysql.rds_reset_external_master();
    ```
    

### 4.2. Prod 환경 마이그레이션 수행 단계

Dev 환경에서의 모의 무중단 DB 마이그레이션을 진행한 후 개선 사항을 반영하여 진행할 계획입니다. 

**1. 전체 데이터 로드 (Full Load)**

**2. 변경분 지속 복제 (CDC)**

**3. 컷오버 (Cut-over)**

1. 데이터베이스 정합성 검증