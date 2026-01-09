클라우드 1단계 설계 위키 페이지 입니다.

---
목차
1. [도입 배경](https://github.com/100-hours-a-week/11-team-service-wiki/wiki/Big-Bang-%EB%B0%B0%ED%8F%AC#1-%EB%8F%84%EC%9E%85-%EB%B0%B0%EA%B2%BD-%EB%B0%8F-%ED%95%9C%EA%B3%84-%EB%B6%84%EC%84%9D)<br>
1-1. [도입 배경](https://github.com/100-hours-a-week/11-team-service-wiki/wiki/Big-Bang-%EB%B0%B0%ED%8F%AC#1-1-%EB%8F%84%EC%9E%85-%EB%B0%B0%EA%B2%BD) <br>
1-2. [클라우드 도입 이유](https://github.com/100-hours-a-week/11-team-service-wiki/wiki/Big-Bang-%EB%B0%B0%ED%8F%AC#1-2-%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-%EB%8F%84%EC%9E%85-%EC%9D%B4%EC%9C%A0) <br>
1-3. [AWS 사용 이유](https://github.com/100-hours-a-week/11-team-service-wiki/wiki/Big-Bang-%EB%B0%B0%ED%8F%AC#1-3-aws-%EC%82%AC%EC%9A%A9-%EC%9D%B4%EC%9C%A0) <br>
1-4. [Big Bang 배포 선택 이유 및 한계 분석](https://github.com/100-hours-a-week/11-team-service-wiki/wiki/Big-Bang-%EB%B0%B0%ED%8F%AC#1-4-big-bang-%EB%B0%B0%ED%8F%AC-%EC%84%A0%ED%83%9D-%EC%9D%B4%EC%9C%A0-%EB%B0%8F-%ED%95%9C%EA%B3%84-%EB%B6%84%EC%84%9D) <br>
2. [빅뱅 배포](https://github.com/100-hours-a-week/11-team-service-wiki/wiki/Big-Bang-%EB%B0%B0%ED%8F%AC#2-%EB%B9%85%EB%B1%85-%EB%B0%B0%ED%8F%AC) <br>
2-1. [EC2 인스턴스 타입 선정 기준](https://github.com/100-hours-a-week/11-team-service-wiki/wiki/Big-Bang-%EB%B0%B0%ED%8F%AC#2-1-ec2-%EC%9D%B8%EC%8A%A4%ED%84%B4%EC%8A%A4-%ED%83%80%EC%9E%85-%EC%84%A0%EC%A0%95-%EA%B8%B0%EC%A4%80-t2--t3-micro--small--medium) <br>
2-2. [웹서버 선택 근거](https://github.com/100-hours-a-week/11-team-service-wiki/wiki/Big-Bang-%EB%B0%B0%ED%8F%AC#2-2-%EC%9B%B9%EC%84%9C%EB%B2%84-%EC%84%A0%ED%83%9D-%EA%B7%BC%EA%B1%B0) <br>
2-3. [배포 프로세스 설계](https://github.com/100-hours-a-week/11-team-service-wiki/wiki/Big-Bang-%EB%B0%B0%ED%8F%AC#2-3-%EB%B0%B0%ED%8F%AC-%ED%94%84%EB%A1%9C%EC%84%B8%EC%8A%A4-%EC%84%A4%EA%B3%84) <br>
2-4. [구성도 작성](https://github.com/100-hours-a-week/11-team-service-wiki/wiki/Big-Bang-%EB%B0%B0%ED%8F%AC#2-4-%EA%B5%AC%EC%84%B1%EB%8F%84-%EC%9E%91%EC%84%B1) <br>

## 1. 도입 배경 및 한계 분석

### 1-1. 도입 배경

### **1. 서비스 상황**

- 스타트업 초기 단계, MVP 출시까지 2주 남음
- 디스콰이엇 공개를 통한 외부 테스트 및 피드백 수집 목적
- 2주간 누적 서비스 이용자 수 600명을 목표

**예상 트래픽**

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

### **1-2. 클라우드 도입 이유**

### **1. 대안 검토**

로컬 서버 호스팅 방식과 클라우드 서비스를 이용한 호스팅 방식을 고려했습니다.

### **a. 로컬 서버 호스팅 방식**

저희 클라우드팀에서 작업용 노트북을 제외한 가용 가능한 하드웨어 자원은 MacBook Pro M2 256GB 모델입니다. MVP 서버 운영에 필요한 충분한 성능을 보유하고 있어 로컬 호스팅을 고려해볼 만했습니다.

### **로컬 서버 호스팅 방식이 MVP 서버 운영에 적합하다고 판단한 근거**

---

**1. 소규모 트래픽 목표**

- 디스콰이엇이라는 서비스 홍보 플랫폼을 통해 테스트 유저를 모으고, 개선을 위한 피드백 수집 목적으로 운영하기로 결정했습니다.

**2. 예측 트래픽 수용 가능성**

트래픽 예측은 어렵습니다. 디스콰이엇에 서비스를 홍보했을 때 얼마나 노출될지, 반응이 어떨지 예측하기 어렵기 때문입니다.

다만 유사 사례 분석을 통해 어느 정도 짐작이 가능합니다.

| 지표 | 수치 | 비고 |
| --- | --- | --- |
| 2주간 예상 클릭 | 600명 | 유사 포스트 기반 |
| 예상 실사용자 | 5명 미만 | 테스트 목적 고려 |
| DAU | 30명 | 여유 있게 산정 |
| 최대 동시접속자 | 10명 | 사용 시간 분산 고려 |

**추산 근거**

디스콰이엇에 등록된 유사 포스트들을 분석한 결과:

- 4일간 약 190명, 6일간 약 260명의 조회수 기록
- 하루 평균 40~50명이 포스트를 조회하는 것으로 확인

다만 본 서비스는 실제 타겟층 대상 홍보가 아닌 테스트 유저 모집 목적으로 디스콰이엇에 출시할 예정입니다. 서비스를 직접 사용해볼 의향이 있는 테스트 유저는 제한적일 것으로 판단하여, 위와 같이 추산하였으며 이를 수용할 수 있을 거라 생각했습니다.

### 한계점

---

기기의 성능 면에서는 실현 가능하나, 다음과 같은 현실적 제약으로 로컬 서버 호스팅을 선택하지 않았습니다.

1. **네트워크 관련 이슈**
    - 네트워크 장애 발생시 직접 해결하기 어렵습니다.
    - 카카오테크 부트캠프에 구성되어있는 네트워크망을 사용하는건 현실적으로 불가능합니다.
2. **가용성 이슈**
    - **24시간 유지가 필요한 이유**
        - 서비스 운영이 아닌, 개발팀이 언제든지 배포하고 테스트할 수 있는 환경 제공 목적
    - **24시간 유지가 어려운 이유**
        - 불가능하진 않으나, 2주 MVP 개발 기간 동안 24시간 모니터링에 인적 리소스를 투자하는 것은 비효율적
        - 자동화 도구로 해결 가능하나, 현 단계에서는 중요도가 낮다고 판단

---

### **b. 클라우드 서버 호스팅 방식**

MVP단계에서는 피드백을 수집하기 위함으로써 개발팀이 언제든지 배포하고 테스트할 수 있는 환경 제공을 하는 게 중요하다고 생각하였습니다.

또한 확장성도 함께 고려하여 로컬PC 호스트 방식보다 클라우드 서비스를 사용이 더 관리가 효율적이고 확장성이 뛰어나기에 이를 채택하기로 결정하였습니다.

### **클라우드 서비스를 선택한 이유**

---

- 테스트 유저의 서비스 이용에 문제가 없어야 합니다.
    
    MVP 단계에서 테스트 유저가 서비스를 원활하게 이용하고 피드백을 남길 수 있는 환경이 필요합니다.
    
- 개발팀이 원하는 시점에 배포하고 테스트할 수 있는 환경이 필요합니다.
    
    개발은 정규 수업 시간 외에도 진행될 것으로 예상됩니다. 따라서 개발팀이 언제든 배포하고 테스트할 수 있는 환경이 필요하다고 생각했습니다.
    
- 로컬PC 환경에서 이러한 가용성을 확보하기 위해서는 여러 리소스를 투자해야 합니다.
    
    서버 상태를 주기적으로 확인하고, 장애 발생 시 즉시 대응할 수 있어야 하며, 로컬 PC의 전원 관리와 네트워크 상태 유지가 필요합니다.
    
    2주 MVP 개발 기간 동안 이 작업에 인적 리소스를 투자하는 것은 비효율적이라 판단했습니다.
    
- 향후 트래픽 증가에 따라 인프라 확장이 필요한 경우에 대비해 클라우드 서비스 사용이 필요하다고 판단했습니다.

### **1-3. AWS 사용 이유**

### **1. 대표 CSP 6사 비교 결과**
|Q3 2025 글로벌 클라우드 시장 점유율 랭킹|2023 국내 클라우드 서비스 이용 비중 랭킹|
|--|--|
|<div align="center"><img width="500" alt="Group_1" src="https://github.com/user-attachments/assets/b817ab48-1e3b-4c6e-a11a-b1411a41c498" /></div>|<div align="center"><img width="400" alt="Group_1" src="https://github.com/user-attachments/assets/0a1ae067-ea1e-4301-a331-8acfe5c20391" /></div>|
|https://www.statista.com/chart/18819/worldwide-market-share-of-leading-cloud-infrastructure-service-providers/|과학기술정보통신부가 발표한 ‘2023 부가통신사업 실태조사’ 자료에 따른 국내 클라우드 서비스 시장 점유율이다.  <출처=연합>|

Q3 2025 글로벌 클라우드 시장 점유율 랭킹과 2023 국내 클라우드 서비스 이용 비중 랭킹을 참고하여 글로벌 랭킹 top 3사와 국내 클라우드 top 3사의 각 특징을 알아보고 장단점을 비교했다. 

AWS

- 글로벌 시장 점유율 1위, 스타트업부터 대기업까지 폭넓게 사용
- 세밀한 과금, 예측 어려움, 예약 인스턴스 제공
- 가장 많은 기능과 서비스, 가장 다양한 인스턴스 유형 제공
- 사용 초기에는 어려울 수 있음, 방대한 문서와 학습 자료 제공
- 최고 수준의 안정성, 확장성이 중요할 경우와 성숙한 생태계와 풍부한 커뮤니티 지원이 필요한 경우에 적합

Azure

- 마이크로프트 기업용 소프트웨어와의 통합성이 뛰어나며, 온프레미스 환경과의 연동에 강점을 가짐
- 마이크로프트 제품 사용하는 기업에게 할인 제공, 요금 예상 시뮬레이터 우수
- 서비스 다양성은 AWS 대비 다소 제한적
- 마이크로소프트 환경에 익숙한 사용자에게 친숙한 직관적인 인터페이스
- 하이브리드 클라우드 전략 및 윈도우, 마이크로프트 생태계를 활용할 때 적합, 엔터프라이즈 환경에 최적화되어 있으며 보안, 규정 준수가 중요한 금융, 공공기관에 적합

GCP

- 데이터 분석과 AI 서비스에 강점을 가짐
- 장기 사용 시 추가 할인 혜택 제공, 초단위 과금, 선결제 할인 제공
- 일부 범용적 기능 제한적
- 사용하기 쉬운 인터페이스, 간편한 설정 방법으로 시작하기 쉽고 관리가 간편
- 빅데이터, 머신러닝 중심의 워크로드에 적합

네이버 클라우드

- 국내 토종 CSP 중 상위권의 점유율
- 트래픽 30GB 무료, 원화 과금으로 환율 변동 이슈 없음
- 다수의 한글 문서 및 국내 커뮤니티 지원
- 네이버 데이터, 애널리틱스 서비스와 결합된 제품 제공
- 한글 지원이 중요하거나 네이버 생태계와의 연계 필요 시 적합

NHN 클라우드

- **게임, 이커머스, 핀테크, 메시징 등의 사업을 위한 맞춤형 클라우드 제공**
- 트래픽 20GB 무료, 원화 과금으로 환율 리스크 없음
- 대형 CSP 대비 **현지 대응 빠름** 및 국내 기업 지원에 특화
- 중소기업에 유리한 가격 정책

KT 클라우드

- 국내 최초 CSAP 인증, 전국 13개 IDC 운영으로 대규모 인프라 보유
- 통신 인프라 및 5G 기반 엣지 컴퓨팅 연계 가능
- 트래픽 30GB 무료, 원화 과금으로 환율 변동 이슈 없음
- 다소 부족한 튜토리얼 양, 기본 문서 제공
- 안정적인 네트워크 품질 및 공공기관 구축 사례 풍부
- 공공기관, 금융기관, 엔터프라이즈 고객에 적합

대표적인 CSP 6사의 특징을 조사·비교한 결과, 본 프로젝트의 **스타트업 컨셉의 MVP 개발**이라는 특성에 부합하는 AWS, Azure, GCP, 네이버 클라우드, NHN 클라우드를 주요 후보로 선정하였다.

|  | AWS | Azure  | GCP | 네이버 클라우드 | NHN cloud |
| --- | --- | --- | --- | --- | --- |
| 팀원들의 사용 경험 유무 | 두 명 모두 경험 있음 | 두 명 모두 경험 없음 | 한 명만 경험 있음 | 두 명 모두 경험 없음 | 두 명 모두 경험 없음 |
| 사례 축적도 기반 레퍼런스 확보의 용이성 | 높음 | 보통 | 보통 | 보통 | 보통 |
| 기능의 다양성 | 높음  | 보통 | 보통 | 보통 | 보통 |
| 크레딧 및 지원금 | 1년 프리티어 계정 사용 가능, 100만원 사용 지원금 수령 | 1개월 $200 크레딧 | 3개월 $300 크레딧 | 3개월 10만원 크레딧 | 1년간 20만원 크레딧 사용 가능 |

비교에 있어 제시한 기준은 팀원들의 사용 경험 유무, 지원금 및 크레딧 그리고 사례 축적도에 기반한 레퍼런스 확보의 용이성 그리고 추후 확장성이다. 팀원들의 사용 경험 유무는 2주라는 짧은 MVP 출시 기간 내에 필요한 기능을 학습하여 구현할 수 있는가를 판단하기 위한 기준이며, 사례 축적도에 기반한 레퍼런스 확보의 용이성은 구축 단계 및 에러 발생 시 참고할 수 있는 자료의 풍부함을 통해, 제한된 기간 내 안정적인 구축이 가능한지를 가늠하기 위함이 목적이다. 또한 기능의 다양성 비교를 통해 추후 확장에 제약이 발생하는지를 검토하기 위한 기준이며 크레딧 및 지원금은 투자할 수 있는 금액을 최소화하고자 하는 상황에서 고려해야 할 사항이다. 

팀원들의 사용 경험 유무를 기준으로 보았을 때 AWS는 팀원 모두가 사용해 본 경험이 있는 서비스로 AWS를 사용할 시 빠른 구축과 에러에 보다 빠르게 대응할 수 있을 것이라고 보았으며 이는 확실한 동작을 최우선으로 삼은 MVP 목적과 부합한다고 판단했다.

사례 축적도 기반 레퍼런스 확보의 용이성을 비교해 본 결과에서도 AWS는 글로벌 클라우드 마켓 점유율 29%이라는 시장 점유율을 보이고 국내에서도 이용 비중 1위를 차지해 이룬 성숙한 생태계와 풍부한 커뮤니티를 기반으로 방대한 공식 문서와 학습 자료가 마련되어 있다는 점에서 AWS가 가장 높은 우위를 차지한다고 판단했다.

추후 확장성을 고려한 기능의 다양성 측면에서도 AWS는 200개 이상의 기능과 서비스로 가장 많은 기능을 제공하고 있어 이 점에서도 AWS가 가장 높은 강점을 보이며 도입 시 향후 서비스 확장에 제약이 가장 적을 것이라고 판단했다.

또한 AWS 사용료 100만 원 지원금을 활용함으로써, AWS 사용 시 추가적인 비용 부담 없이 MVP 운영 환경을 구성할 수 있을 것으로 판단했다.

현재 팀 상황을 고려하여 제시한 네 가지 기준을 종합적으로 비교한 결과, 위와 같은 이유로 본 프로젝트에는 AWS가 가장 도입 적합한 CSP라고 판단하여 최종적으로 이를 사용하기로 결정하였다.

### **1-4. Big Bang 배포 선택 이유 및 한계 분석**

- **빠른 구축 우선**: 2주 내 MVP 출시를 위해 복잡한 배포 파이프라인 구축보다 빠른 배포가 중요
- **예상 일일 배포량**: 1~2건으로 배포 주기가 짧을 것으로 예상

### 한계 및 문제점

| 항목 | 현재 상황 | 잠재적 문제 |
| --- | --- | --- |
| 다운타임 | 배포 시 약 10~15분 서비스 중단 | MVP 단계에선 허용 가능하나, 사용자 증가 시 불만 발생 |
| 휴먼 에러 | 수동 명령어 입력 (git pull, 재시작 등) | 오타, 순서 실수로 장애 발생 가능 |
| 롤백 어려움 | 이전 버전 복구 절차 없음 | 배포 실패 시 복구에 추가 시간 소요 |
| 확장성 | 단일 EC2에 WS/WAS/FastAPI/DB 모두 배치 | 트래픽 증가 시 스케일 아웃 불가 |
| 배포 빈도 | 일 1~2건 수작업 가능 | 배포 빈도 증가 시 병목 발생 |

<!-- notionvc: 129a379f-58b8-4949-b828-d63ab589a3aa -->

## 2. 빅뱅 배포

## 2-1. EC2 인스턴스 타입 선정 기준 (T2 / T3, micro / small / medium)

### 1. 인스턴스 타입 선정 배경

- Backend: Spring Boot
- Database: MySQL
- Frontend: React(JS)
- FastAPI

### 2. micro / small 선택 근거

경험에 의한 판단으로 micro 대신 최소 small 이상의 인스턴스 사용으로의 결정

- t2.micro 환경에서
    - Spring Boot와 MySQL만 실행해도 메모리 여유가 매우 제한적

### 3. small / medium 선택 근거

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

### 4. T2와 T3 계열 선택 근거

### 계열별 특성 비교

| 계열 | vCPU | 특성 |
| --- | --- | --- |
| T2 | 1 | 단일 vCPU 기반 처리 |
| T3 | 2 | 멀티스레드 및 동시 처리에 유리 |

### T3 선택 이유

- 프론트엔드, 백엔드, fastapi, MySQL을 모두 한 인스턴스에서 가동을 시키기에 최악의 경우 부하가 겹칠 수 있다. 이때를 대비하여 안정성을 생각해 t2보다는 t3를 선택하는 것이 안전하다.

따라서 본 서비스 특성상

단일 vCPU 기반의 T2보다 두 개의 vCPU를 사용하는 T3 계열이 더 적합하다고 판단한다.

### 5. 종합 판단

- Spring Boot와 MySQL 실행으로 small 이상의 사양 필요
- 프론트엔드, 백엔드, fastapi, MySQL 감당을 위해 t2보다는 t3 선택하는 것이 안전

### 검증 

**왜 인스턴스 타입을 선정해야 하는가?**

목표 최대 동시접속자 10명을 기준으로, 서버가 최소한 이 부하를 안정적으로 견딜 수 있어야 한다고 판단했습니다. 그러나 각 인스턴스 타입별로 실제 어느 정도의 부하를 감당할 수 있는지는 공식 문서만으로 알 수 없습니다.

따라서 간단한 백엔드(Spring) + 데이터베이스(Mysql) 구조에서 **회원가입 API 부하테스트**를 진행하여 각 인스턴스의 한계 지점을 직접 측정하고 모니터링했습니다.
<img width="1800" height="795" alt="2026-01-09_11 45 41" src="https://github.com/user-attachments/assets/328a56f8-3b4a-473e-9846-c60e3588cb03" />
<img width="1800" height="935" alt="스크린샷 2026-01-09 오후 2 11 27" src="https://github.com/user-attachments/assets/3f06ec80-8c8e-4a83-9c15-a2c445e31f60" />
<img width="1800" height="795" alt="스크린샷 2026-01-09 오전 11 21 21" src="https://github.com/user-attachments/assets/0eff3b5a-c9b8-490a-9621-2c844484ce14" />
<img width="1800" height="935" alt="스크린샷 2026-01-09 오후 2 11 34" src="https://github.com/user-attachments/assets/5d6cb930-cb72-499c-8953-d13fe457f667" />
<img width="1800" height="795" alt="스크린샷 2026-01-09 오후 1 25 42" src="https://github.com/user-attachments/assets/ac317716-d9be-4ae8-9518-207ecfdfc087" />
<img width="1800" height="935" alt="스크린샷 2026-01-09 오후 2 11 39" src="https://github.com/user-attachments/assets/a8186b38-3624-42d7-b5e9-9cac3227720e" />


## 2-2. 웹서버 선택 근거

```
IIS
Microsoft에서 개발한 웹 서버 소프트웨어
- Windows Server 운영체제에 기본 내장되어 있는 소프트웨어.
- Windows 전용으로, 다른 운영체제에서는 사용이 어려움.
- ASP.NET 등 Microsoft 생태계와 밀접하게 연동됨.
- 사용자 커뮤니티가 Apache, Nginx에 비해 부족
- 오픈소스가 아니므로 확장성이 다소 떨어질 수 있음.

IHS
IBM에서 개발한 웹 서버 소프트웨어
- Apache 웹 서버의 기능을 그대로 사용할 수 있음.
- IBM의 지원 및 유지보수가 제공됨.
- 대규모 기업용 애플리케이션에서 안정성이 높음.
- 상용 제품으로, 라이선스 비용이 발생할 수 있음.
- Apache와 마찬가지로 설정이 복잡할 수 있음.

Apache
Apache Software Foundation에서 개발한 웹 서버 소프트웨어
- 오픈소스로 무료로 사용할 수 있음.
- 다양한 모듈과 플러그인을 지원하여 기능 추가가 가능해 확장성이 높음.
- 다양한 운영체제에서 사용 가능함.
- 튜토리얼, 기술 지원 등 문서 자료가 방대함
- 프로세스 기반 구조로 각 연결 당 하나의 프로세스를 생성해 자원 소모가 큼
- 동시 접속자가 많은 겨우 성능 저하 가능성이 있음
- C/C++로 개발되어 있어서 메모리 누수 등의 문제가 발생할 수 있음.

Nginx
Nginx, Inc에서 개발한 웹 서버 소프트웨어
- 쓰레드를 적게 사용하여 저용량의 메모리를 사용하고 CPU 소모가 적음.
- Reverse Proxy 및 Load Balancing 등의 기능을 내장함.
- 동시 접속자 처리 능력이 높음.
- 모듈이 적은 편이며, 설정이 복잡할 수 있음.
- 동적 컨텐츠 처리 불가 

Lighttpd
빠르고 경량화된 웹 서버 소프트웨어.
- 높은 처리 속도와 낮은 메모리 사용량.
- 다양한 모듈을 지원하여 확장성이 높음.
- Apache보다 적은 메모리를 사용하며 더 빠른 속도를 보인다. 
- 설치와 설정이 비교적 쉽다.
- Nginx보다 CPU 사용량이 많다.
- 커뮤니티와 지원이 Nginx보다 약하다. 
- Reverse Proxy, LoadBalancing 등의 기능이 Nginx보다 부족할 수 있음.

Caddy
공식적으로 Let's Encrypt 인증서를 제공하며 HTTPS 지원이 강화된 오픈소스 웹 서버 소프트웨어.
- HTTPS 설정이 간단하고 쉽게 구축할 수 있음.
- HTTPS 리디렉션을 대부분 자동으로 처리.
- 자동 인증서 갱신이 가능함.
- 기본적으로 HTTP/2를 지원함.
- Nginx와 비교하여 모듈이 적은 편이며, 설정이 다소 제한적임.
- 설정 방식이 Apache, Nginx와 달라 이전하는 경우 이전이 여러움.
```

웹서버는 어플리케이션 로직을 수행하기보다 클라이언트로부터의 요청을 안정적으로 수용하고 백엔드 시스템을 보호하는 역할을 하는 것이 올바른 책임 분리라고 생각했다.

웹서버로서 정적 파일을 원활히 제공하고 https 및 리버스 프록시 기능을 수행해 어플리케이션 보안을 강화하고 이후 서비스의 트래픽이 높아졌을 때에도 높은 성능으로 원활하게 동작하기를 기대했다.

성능 비교를 위한 기준으로 평균 응답 지연시간과 시간 당 처리 요청량 그리고 메모리 사용량으로 삼았으며 관련 자료 조사 결과 아래와 같은 결과를 확인할 수 있었다. 

|평균 응답 지연시간, 처리량 비교|최대 시스템 메모리 사용량 비교|
|--|--|
|<img width="576" alt="caddy_static_max_mem" src="https://github.com/user-attachments/assets/e6d80024-4cbb-4694-ac4c-35bd8e4a1e66" />|<img width="576" alt="caddy_static_max_mem" src="https://github.com/user-attachments/assets/b5205edc-48aa-4fee-8189-96c3bac9c19a" />|
|https://community.traefik.io/t/traefik-performance-lags-behind-nginx-and-caddy/28919/4|https://www.net7.be/blog/article/caddy_vs_nginx_vs_apache.html|

좌측의 첫 번째 자료는 Nginx는 Apache, Traefik, Haproxy와 비교했을 때 가장 낮은 응답 지연 시간 값을 보였으며 처리량에서는 가장 우수한 값을 내는 것을 보여주는 자료이다. 
두 번째 자료에서는 Apache, Caddy와 비교하였을 때 가장 적은 메모리 사용량을 보이는 것을 확인할 수 있었다. 

위 자료를 참고하여 언급한 요구사항에 가장 부합하는 웹서버는 Nginx라고 판단해 이를 채택해 사용하기로 결정하였다. 

## **2-3. 배포 프로세스 설계**

### INFO

배포 담당자: 클라우드 리더 (sol)

사용 도구: ssh, git

소요시간: 약 30분 소모 예상

다운타임: .

### **1. 첫 배포 시 환경 세팅**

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
    

### 2. 빌드 (수동 통합)

필요성

1. 서버 환경 기준으로 빌드 성공여부가 중요함
- 개발자마다 로컬 환경(JDK, Gradle 버전 등)이 달라 빌드 결과가 다를 수 있음
- 서버에서 빌드 성공해야 코드 통합이 완료된 것으로 판단
- 실제로 JDK 버전 불일치로 빌드 실패를 경험
1. 서버 빌드 비용이 크지 않음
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

### 3. 실행 (수동 배포)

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
        

### 4. 서버 응답 확인

- [ ]  서버 응답 확인
- 백엔드
    
    ```bash
    # 내부에서 루프백 주소로 서버 응답 확인
    $ curl <http://localhost:8080/api/health>
    
    ```
    
    혹은
    
    ```bash
    # 외부에서 도메인 주소로 서버 응답 확인
    $ curl <http://$>{도메인 주소}:8080/api/health
    
    ```
    
- 프론트엔드
    
    ```bash
    # 내부에서 루프백 주소로 서버 응답 확인
    $ curl <http://localhost:3000/health>
    
    ```
    
    혹은
    
    ```bash
    # 외부에서 도메인 주소로 서버 응답 확인
    $ curl <http://$>{도메인 주소}:3000/health
    
    ```
    
- fastAPI
    
    ```bash
    # 내부에서 루프백 주소로 서버 응답 확인
    $ curl <http://localhost:8000/api/health>
    
    ```
    
    혹은
    
    ```bash
    # 외부에서 도메인 주소로 서버 응답 확인
    $ curl <http://$>{도메인 주소}:8000/api/health
    
    ```
    

### 5. 트러블 슈팅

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
            

### 2-2. 신규 버전 배포 시 가이드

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
        
2. `1-2. 빌드` , `1-3. 실행` `1-4. 서버 응답 확인` 을 순차적으로 수행하고 에러 발생 시 `1-5. 트러블 슈팅` 을 참고해 해결

## 2-4. 구성도 작성

<img width="700" alt="제목 없는 다이어그램 drawio (3)" src="https://github.com/user-attachments/assets/175ced0d-a6e1-40f1-87a2-d7036055859f" />