# 설계 
## [1. Big Bang 배포 설계](https://github.com/100-hours-a-week/11-team-service-wiki/wiki/Big-Bang-%EB%B0%B0%ED%8F%AC)
## [2. CI(지속적 통합) 파이프라인 구축 설계](https://github.com/100-hours-a-week/11-team-service-wiki/wiki/CI(%EC%A7%80%EC%86%8D%EC%A0%81-%ED%86%B5%ED%95%A9)-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EA%B5%AC%EC%B6%95-%EC%84%A4%EA%B3%84)
## [3. CD(지속적 배포) 파이프라인 구축 설계](https://github.com/100-hours-a-week/11-team-service-wiki/wiki/CD(%EC%A7%80%EC%86%8D%EC%A0%81-%EB%B0%B0%ED%8F%AC)-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EA%B5%AC%EC%B6%95-%EC%84%A4%EA%B3%84)
## [4. Docker 컨테이너화 배포 설계](https://github.com/100-hours-a-week/11-team-service-wiki/wiki/4%EB%8B%A8%EA%B3%84-Docker-%EC%BB%A8%ED%85%8C%EC%9D%B4%EB%84%88%ED%99%94-%EB%B0%B0%ED%8F%AC)
## [5. 쿠버네티스 설계 문서](https://github.com/100-hours-a-week/11-team-service-wiki/wiki/%EC%BF%A0%EB%B2%84%EB%84%A4%ED%8B%B0%EC%8A%A4-%EC%84%A4%EA%B3%84-%EB%AC%B8%EC%84%9C-%E2%80%90-Kubeadm-%EC%98%A4%EC%BC%80%EC%8A%A4%ED%8A%B8%EB%A0%88%EC%9D%B4%EC%85%98)
---

# 마일스톤별 수행 내용 
## [M1 - 빅뱅 배포 구현](https://github.com/100-hours-a-week/11-team-service-wiki/wiki/M1-%E2%80%90-%EB%B9%85%EB%B1%85-%EB%B0%B0%ED%8F%AC-%EA%B5%AC%ED%98%84)

## [M2 - 빅뱅 배포용 CI/CD 파이프라인 구현 (기본 자동화) ](https://github.com/100-hours-a-week/11-team-service-wiki/wiki/M2-%E2%80%90-%EB%B9%85%EB%B1%85-%EB%B0%B0%ED%8F%AC%EC%9A%A9-CI-CD-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EA%B5%AC%ED%98%84-(%EA%B8%B0%EB%B3%B8-%EC%9E%90%EB%8F%99%ED%99%94))
## [M3 - IaC 를 활용한 인프라(VPC, EC2, SG) 변환](https://github.com/100-hours-a-week/11-team-service-wiki/wiki/M3--%E2%80%90-IaC-%EB%A5%BC-%ED%99%9C%EC%9A%A9%ED%95%9C-%EC%9D%B8%ED%94%84%EB%9D%BC(VPC,-EC2,-SG)-%EB%B3%80%ED%99%98)
## [M4 - SLI/SLO 설계](https://github.com/100-hours-a-week/11-team-service-wiki/wiki/%5BM4%5D-%E2%80%90-SLI-SLO-%EC%84%A4%EA%B3%84)
## [M5 - 수동 롤백 프로세스 정립 및 장애 알림 시스템 구축](https://github.com/100-hours-a-week/11-team-service-wiki/wiki/%5BM5%5D-%EC%88%98%EB%8F%99-%EB%A1%A4%EB%B0%B1-%ED%94%84%EB%A1%9C%EC%84%B8%EC%8A%A4-%EC%A0%95%EB%A6%BD-%EB%B0%8F-%EC%9E%A5%EC%95%A0-%EC%95%8C%EB%A6%BC-%EC%8B%9C%EC%8A%A4%ED%85%9C-%EA%B5%AC%EC%B6%95)
## [M6 - 부하 테스트 시나리오 설계, 구현](https://github.com/100-hours-a-week/11-team-service-wiki/wiki/M6-%E2%80%90-%EB%B6%80%ED%95%98-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%8B%9C%EB%82%98%EB%A6%AC%EC%98%A4-%EC%84%A4%EA%B3%84,-%EA%B5%AC%ED%98%84)
## [M8 - 1차 배포 완료:  비용 예측 리포트 ](https://github.com/100-hours-a-week/11-team-service-wiki/wiki/M8-%E2%80%90-1%EC%B0%A8-%EB%B0%B0%ED%8F%AC-%EC%99%84%EB%A3%8C:--%EB%B9%84%EC%9A%A9-%EC%98%88%EC%B8%A1-%EB%A6%AC%ED%8F%AC%ED%8A%B8)
## [무중단 DB 마이그레이션 계획서](https://github.com/100-hours-a-week/11-team-service-wiki/wiki/%EB%AC%B4%EC%A4%91%EB%8B%A8-DB-%EB%A7%88%EC%9D%B4%EA%B7%B8%EB%A0%88%EC%9D%B4%EC%85%98-%EA%B3%84%ED%9A%8D%EC%84%9C)
## [[무중단 DB 마이그레이션 보고서]]
## [M9 - 도커 기반 배포 구조 전환](https://github.com/100-hours-a-week/11-team-service-wiki/wiki/M9-%E2%80%90-%EB%8F%84%EC%BB%A4-%EA%B8%B0%EB%B0%98-%EB%B0%B0%ED%8F%AC-%EA%B5%AC%EC%A1%B0-%EC%A0%84%ED%99%98)
## [M10 - 도커 기반 CI/CD 파이프라인 재설계 및 구현](https://github.com/100-hours-a-week/11-team-service-wiki/wiki/M10-%E2%80%90-%EB%8F%84%EC%BB%A4-%EA%B8%B0%EB%B0%98-CI-CD-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EC%9E%AC%EC%84%A4%EA%B3%84-%EB%B0%8F-%EA%B5%AC%ED%98%84)
## [M13 - 중앙 집중식 모니터링 시스템 구축](https://github.com/100-hours-a-week/11-team-service-wiki/wiki/M13-%E2%80%90-%EC%A4%91%EC%95%99-%EC%A7%91%EC%A4%91%EC%8B%9D-%EB%AA%A8%EB%8B%88%ED%84%B0%EB%A7%81-%EC%8B%9C%EC%8A%A4%ED%85%9C-%EA%B5%AC%EC%B6%95)