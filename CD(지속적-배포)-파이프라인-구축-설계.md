### 1. 도입 배경

### 1-1. 1단계(Big Bang 배포)의 한계

1단계에서는 MVP 출시를 위해 수동 배포 방식을 채택했다. 빠른 구축이 가능했지만, 다음과 같은 한계가 존재한다.

- **다운타임**: 배포 시 약 10~15분 서비스 중단. MVP 단계에서는 허용 가능하나, 사용자 증가 시 불만 발생 예상
- **휴먼 에러**: 수동 명령어 입력 과정에서 오타, 순서 실수로 장애 발생 가능
- **롤백 어려움**: 이전 버전 복구 절차가 없어 배포 실패 시 복구에 추가 시간 소요
- **배포 빈도 제한**: 수작업 기반으로 일 1~2건은 가능하나, 빈도 증가 시 병목 발생

### 1-2. CD 도입 목적

1. **배포 자동화**: 수동 작업 제거로 휴먼 에러 방지
2. **배포 빈도 증가 대응**: 하루 수회 배포에도 병목 없이 대응
3. **빠른 롤백**: 문제 발생 시 즉시 이전 버전으로 복구
4. **다운타임 최소화**: 무중단 배포를 통한 서비스 연속성 확보

### 1-3. 적용 시점

**v1 → v2 전환 시점에 CD 도입**

MVP(v1)에서는 수동 CI/CD로 빠른 개발을 우선했다. v2부터는 실사용자가 유입되기 시작하고, 서비스가 멈춰서는 안 되는 상황이 된다. 또한 긴급 버그 수정 등으로 배포 빈도가 증가할 것으로 예상되어, 이 시점에 CD를 도입하는 것이 적절하다고 판단했다.

### 1-4. CD 도구 선택
CD 도구를 선택할 때 고려한 점

**빠른 도입**: V1 → V2 전환 시점에 맞춘 빠른 CD 도입이 필요함
**안정성**: 검증된 생태계와 문서로 예기치 못한 이슈 최소화
**낮은 학습 곡선**: 이미 CI단계에서 GitHub Actions를 사용하기 떄문에, 추가 학습 비용 최소화


도구 | GitHub 통합 | 학습 곡선 | 인프라 구축 | 비용 (팀 규모)
-- | -- | -- | -- | --
GitHub Actions | 기본 제공 (동일 플랫폼) | YAML 기반, CI 도구와 동일 | 불필요 | 무료 (Public), 2,000분/월 (Private)
Jenkins | 플러그인 연동 필요 | 별도 학습 필요, UI 기반 설정 | 필요 (전용 서버 구축 및 관리) | 무료 (서버 비용 별도)
AWS CodePipeline | GitHub 연동 설정 필요 | AWS 콘솔 기반 | 불필요 (관리형 서비스) | $1/파이프라인/월 + 사용량
GitLab CI/CD | GitLab 레포지토리 필요 | YAML 기반 | 불필요 | 무료 (Public), 400분/월 (Private)
ArgoCD | GitHub 연동 가능 | GitOps 개념 학습 필요 | 필요 (Kubernetes 클러스터) | 무료 (클러스터 비용 별도)


**GitHub Actions를 선택한 이유는 명확하다.**
이미 2단계에서 CI를 GitHub Actions로 구축했다. 같은 플랫폼에서 CD까지 관리하면 추가로 배워야 할 것이 없다. GitHub 레포지토리 하나에서 코드 관리부터 배포까지 모든 것을 처리할 수 있다.

**왜 Jenkins는 선택하지 않았는가**
Jenkins를 검토하지 않은 것은 아니다. Jenkins는 높은 커스터마이징이 가능한 강력한 도구다. 하지만 우리 상황에서는 불필요한 복잡도를 추가한다고 판단했다.
먼저, 커스터마이징이 필요한 상황이 아니었다. 우리가 필요한 건 SSH로 EC2에 배포하고, Health Check를 수행하고, 실패하면 롤백하고, Discord로 알림을 보내는 것이다. 이 정도는 GitHub Actions Marketplace에 있는 액션들로 충분히 구현할 수 있다. Jenkins의 커스터마이징이 빛을 발하는 경우는 복잡한 멀티 스테이지 배포를 하거나 레거시 시스템과 연동해야 할 때인데, 우리는 단순히 EC2 한 대에 배포하는 것이 전부였다.


---

### 2. 배포 방식 선택

### 2-1. Continuous Delivery vs Continuous Deployment

Continuous Delivery는 프로덕션 배포 전 수동 승인이 필요한 방식이고, Continuous Deployment는 테스트 통과 시 자동으로 프로덕션까지 배포되는 방식이다.

**선택: Continuous Deployment**

선택 근거:

- 배포 빈도가 높음 (개발 단계에서 하루 수회 예상)
- 3명의 소규모 팀으로 별도 승인 프로세스는 오버헤드
- 단, 브랜치 보호 설정으로 특정 권한자만 main 머지 가능하도록 제한
- 2단계에서 설계한 자동화된 테스트 검증을 전제로 함

**승인 프로세스를 생략해도 되는 이유:**

일반적으로 Continuous Delivery 방식에서는 프로덕션 배포 전 별도 승인 단계를 둔다. 그러나 우리 팀의 경우, CI 단계에서 빌드/테스트/정적 분석을 모두 통과해야 머지가 가능하고, main 브랜치는 권한자만 머지할 수 있도록 보호 설정이 되어 있다. 즉, PR 승인 자체가 배포 승인의 역할을 하므로 별도의 승인 단계가 불필요하다고 판단했다.

또한 MVP 이후에도 빠른 피드백 반영이 중요한 서비스 특성상, 승인 대기 시간을 줄이는 것이 더 큰 가치가 있다고 보았다.

### 2-2. 배포 전략 선택

Blue-Green, Canary 같은 무중단 배포 전략은 최소 2대의 서버가 필요하다. 현재 MVP 단계에서는 서버 1대로 운영 중이므로, 서버 1대에서 가능한 In-place Deployment를 우선 적용한다.

**MVP ~ v2 초반: In-place Deployment**

- 기존 서버에서 프로세스 종료 후 새 버전 실행
- 서버 1대에서 가능
- 단, 짧은 다운타임 발생 (프로세스 교체 시간)

**In-place 선택 이유:**

MVP 단계에서는 DAU 30명, 동시접속 최대 10명 수준으로, 짧은 다운타임(수 초~수십 초)이 서비스에 큰 영향을 주지 않는다. Blue-Green 구성을 위해 서버를 2대로 늘리는 것은 비용 대비 효용이 낮다고 판단했다.

다만 v2이후에서 실사용자가 증가하면 다운타임이 문제가 될 수 있으므로, 스케일 아웃 시점에 Blue-Green으로 전환할 계획이다.

**단일 서버 Blue-Green을 선택하지 않은 이유**

그러나 우리는 단일 서버 Blue-Green 방식을 채택하지 않았다. 가장 큰 이유는 메모리 부족 우려 때문이다.

Blue-Green 배포는 배포 순간에 두 버전의 애플리케이션이 동시에 실행된다. 즉, 메모리 사용량이 2배 이상 필요하다. Spring Boot 애플리케이션이 약 512MB~1GB를 사용한다고 가정하면, 두 프로세스를 동시에 띄우는 순간 메모리가 부족해 질 수 있다.

**v2 스케일 아웃 이후: Blue-Green Deployment 전환 검토**

- 즉시 롤백 가능 (트래픽 전환만으로)

---

### 3. CD 파이프라인 설계

### 3-1. 환경 구성

환경은 총 4가지로 구분한다: 로컬, 개발 서버, 스테이징, 프로덕션

- **로컬**: 개발자 PC에서 개발 및 단위 테스트
- **개발 서버**: develop 브랜치 push 시 자동 배포, 통합 테스트
- **스테이징**: release 브랜치 push 시 자동 배포, QA 및 최종 검증
- **프로덕션**: main 브랜치 머지 시 자동 배포, 실서비스

### 3-2. 파이프라인 흐름

1. 개발자가 feature 브랜치에서 작업 후 develop으로 PR 생성
2. CI 파이프라인 실행 (빌드 → 테스트 → 정적 분석 → 아티팩트 저장)
3. CI 통과 + PR 승인 시 develop 머지
4. develop 머지 시 개발 서버에 자동 배포
5. 검증 완료 후 release 브랜치로 PR → 스테이징 자동 배포
6. QA 완료 후 main 브랜치로 PR → 권한자 승인 → 프로덕션 자동 배포
7. 배포 후 Health Check 수행
8. Health Check 실패 시 자동 롤백

### 3-3. 배포 단계 상세

**배포 (Deploy)**

CI 단계에서 생성된 빌드 산출물(프론트엔드: `dist/`, 백엔드: `build/libs/*.jar`)을 SSH를 통해 EC2 서버에 전송한다. 기존 프로세스를 종료하고 새 버전을 실행한다.

배포된 산출물은 타임스탬프로 구분하여 보관한다. (예: `app-20260107-1000.jar`)
이는 롤백 시 이전 버전을 즉시 실행할 수 있도록 하기 위함이다.

**검증 (Health Check)**

배포 완료 후 애플리케이션 기동을 30초 대기한 뒤, Health Check API를 호출한다.
3회 재시도(10초 간격) 후에도 200 응답이 없으면 배포 실패로 판단한다.

```bash
# Health Check 예시
$ curl http://localhost:8080/api/health

```

**롤백 (Rollback)**

Health Check 실패 시 자동으로 롤백을 수행한다.

1. 현재 프로세스 종료
2. 이전 버전 산출물로 교체 (타임스탬프 기반으로 관리된 이전 jar 파일)
3. 애플리케이션 재실행
4. Health Check 재수행
5. 팀 Discord로 알림 발송

---

### 4. 롤백 전략

### 4-1. 자동 롤백

Health Check 실패 또는 배포 스크립트 오류 발생 시 자동으로 롤백한다.

### 4-2. 수동 롤백 기준

새로운 버전에서 긴급 버그가 발견되면 핫픽스 배포를 시도한다. 다만 핫픽스가 2~3회 이상 실패하면 근본적인 문제가 있다고 판단하여 이전 안정 버전으로 롤백한다.

이렇게 기준을 정한 이유는, 핫픽스를 무한정 시도하면 오히려 장애 시간이 길어지고 사용자 경험이 악화되기 때문이다. 빠른 롤백 후 안정적인 환경에서 문제를 분석하는 것이 더 효율적이다.

### 4-3. 롤백 실행 방법

```bash
# 1. 현재 프로세스 종료
$ pkill -f app.jar

# 2. 이전 버전 확인 및 실행
$ cd /home/ubuntu/backend/build/libs
$ ls -la  # 버전 목록 확인
# app-20260107-1000.jar (현재)
# app-20260106-2230.jar (이전)

$ nohup java -jar app-20260106-2230.jar > backend.log 2>&1 &

# 3. Health Check
$ curl http://localhost:8080/api/health

```

---

### 5. 스케일 아웃 시 전략 전환

### 5-1. 스케일 아웃 기준 (가정)

v2 이후 트래픽 규모를 정확히 예측하기는 어렵다. 따라서 가정 기반으로 기준을 설정하고, 실제 운영 데이터를 바탕으로 조정할 계획이다.

- **MVP (v1)**: DAU 30명, 동시접속 10명 가정 → t3.small 1대, In-place 배포
- **v2**: DAU 500명, 동시접속 50명 가정 → t3.medium 2대, Blue-Green 배포
- **v3**: 추후 결정

실제 서비스 운영 후 메모리 사용률, 응답 지연 여부를 모니터링하여 조정할 예정이다.

### 5-2. Blue-Green 전환 시 구성

서버 2대 구성 시, Nginx를 로드밸런서로 활용하여 Blue-Green 배포를 구현한다.

1. Green 환경에 새 버전 배포
2. Green 환경 Health Check
3. Nginx 설정 변경으로 트래픽 전환
4. Blue 환경은 롤백 대기 상태로 유지
5. 안정화 확인 후 Blue 환경 업데이트

이 방식의 장점은 문제 발생 시 Nginx 설정만 변경하면 즉시 이전 버전으로 롤백할 수 있다는 것이다.

---

### 6. 모니터링

### 6-1. 배포 시 모니터링

배포 직후에는 다음 항목을 확인한다.

- **Health Check**: 배포 완료 후 `/api/health` 엔드포인트 호출하여 200 응답 확인
- **로그 확인**: `tail -f backend.log`로 애플리케이션 기동 로그 및 에러 확인
- **알림**: Discord 웹훅으로 배포 성공/실패 결과 자동 알림

### 6-2. 운영 중 모니터링 (v2 이전 도입 검토)

MVP 단계에서는 DAU 30명 수준으로 복잡한 모니터링 시스템 구축보다는 로그 기반 수동 확인으로 충분하다. 다만 v2에서 트래픽 증가 시 다음 도구 도입을 검토한다.

- **CloudWatch**: EC2 CPU, 메모리 사용률 모니터링 및 임계치 초과 시 알림
- **애플리케이션 에러 알림**: 500 에러 발생 시 Discord 알림
- **응답 시간 모니터링**: API 응답 지연 감지

---

### 7. 보안 고려사항

### 7-1. 시크릿 관리

EC2 접속 정보(호스트, 사용자명, SSH 키), Discord 웹훅 URL 등 민감 정보는 GitHub Secrets에 저장하여 관리한다. 워크플로우 파일에 직접 노출하지 않는다.

### 7-2. 접근 제어

- **main 브랜치 보호**: 권한자만 머지 가능, CI 통과 필수
- **SSH 접근 제한**: GitHub Actions Runner IP만 허용 검토

---

### 8. 파이프라인 구성 명세

### 8-1. 트리거 조건

- `develop` 브랜치 push (머지 시) → 개발 서버 배포
- `release` 브랜치 push (머지 시) → 스테이징 배포
- `main` 브랜치 push (머지 시) → 프로덕션 배포

### 8-2. GitHub Actions 워크플로우 예시

```yaml
name: Deploy Backend Develop

on:
  workflow_run:
    workflows: ["Backend CI"]
    types: [completed]
    branches: [develop]

jobs:
  deploy:
    runs-on: ubuntu-latest
    if: ${{ github.event.workflow_run.conclusion == 'success' }}
    
    steps:
      - name: Get short SHA
        id: meta
        run: echo "short_sha=${GITHUB_SHA::8}" >> $GITHUB_OUTPUT

      - name: Download artifact from CI
        uses: actions/download-artifact@v4
        with:
          name: verified-be-jar_${{ steps.meta.outputs.short_sha }}
          github-token: ${{ secrets.GITHUB_TOKEN }}
          run-id: ${{ github.event.workflow_run.id }}
          path: ./artifact
      
      - name: Get timestamp
        id: timestamp
        run: echo "timestamp=$(date +%Y%m%d-%H%M%S)" >> $GITHUB_OUTPUT
      
      - name: Rename jar file
        working-directory: ./artifact
        run: |
          JAR_FILE=$(ls *.jar | head -n 1)
          mv "$JAR_FILE" app-${{ steps.timestamp.outputs.timestamp }}.jar
      
      - name: Deploy to Dev Server
        uses: appleboy/scp-action@master
        with:
          host: ${{ secrets.DEV_HOST }}
          username: ${{ secrets.DEV_USER }}
          key: ${{ secrets.DEV_SSH_KEY }}
          source: "artifact/app-${{ steps.timestamp.outputs.timestamp }}.jar"
          target: "/home/ubuntu/backend"
          strip_components: 1
      
      - name: Execute deployment script
        uses: appleboy/ssh-action@master
        with:
          host: ${{ secrets.DEV_HOST }}
          username: ${{ secrets.DEV_USER }}
          key: ${{ secrets.DEV_SSH_KEY }}
          script: |
            cd /home/ubuntu/backend
            
            # 이전 버전 백업 (롤백용)
            PREVIOUS_JAR=$(ls -t app-*.jar 2>/dev/null | head -n 1)
            echo "PREVIOUS_JAR=$PREVIOUS_JAR" > .deploy_info
            
            # 기존 프로세스 종료
            if pgrep -f "app-.*\.jar" > /dev/null; then
              pkill -f "app-.*\.jar"
              echo "기존 프로세스 종료 완료"
              sleep 3
            fi
            
            # 새 버전 실행
            nohup java -jar app-${{ steps.timestamp.outputs.timestamp }}.jar > backend.log 2>&1 &
            echo "새 버전 실행: app-${{ steps.timestamp.outputs.timestamp }}.jar"
      
      - name: Health Check
        uses: appleboy/ssh-action@master
        id: health_check
        continue-on-error: true
        with:
          host: ${{ secrets.DEV_HOST }}
          username: ${{ secrets.DEV_USER }}
          key: ${{ secrets.DEV_SSH_KEY }}
          script: |
            echo "Health Check 시작 (30초 대기)..."
            sleep 30
            
            # 3회 재시도 (10초 간격)
            for i in 1 2 3; do
              echo "Health Check 시도 $i/3"
              if curl -sf http://localhost:8080/api/health > /dev/null; then
                echo "Health Check 성공"
                exit 0
              fi
              sleep 10
            done
            
            echo "Health Check 실패"
            exit 1
      
      - name: Rollback on failure
        if: steps.health_check.outcome == 'failure'
        uses: appleboy/ssh-action@master
        with:
          host: ${{ secrets.DEV_HOST }}
          username: ${{ secrets.DEV_USER }}
          key: ${{ secrets.DEV_SSH_KEY }}
          script: |
            cd /home/ubuntu/backend
            
            # 현재 프로세스 종료
            pkill -f "app-.*\.jar" || true
            sleep 3
            
            # 이전 버전으로 롤백
            source .deploy_info
            if [ -n "$PREVIOUS_JAR" ] && [ -f "$PREVIOUS_JAR" ]; then
              nohup java -jar "$PREVIOUS_JAR" > backend.log 2>&1 &
              echo "롤백 완료: $PREVIOUS_JAR"
            else
              echo "롤백 실패: 이전 버전 없음"
              exit 1
            fi
      
      - name: Notify Discord - Success
        if: steps.health_check.outcome == 'success'
        uses: sarisia/actions-status-discord@v1
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK }}
          status: success
          title: "개발 서버 배포 성공"
          description: "app-${{ steps.timestamp.outputs.timestamp }}.jar"
      
      - name: Notify Discord - Failure
        if: steps.health_check.outcome == 'failure'
        uses: sarisia/actions-status-discord@v1
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK }}
          status: failure
          title: "개발 서버 배포 실패"
          description: "app-${{ steps.timestamp.outputs.timestamp }}.jar 배포 실패"
      
      - name: Fail workflow if health check failed
        if: steps.health_check.outcome == 'failure'
        run: exit 1
```

### 8-3. 환경변수 관리

추후 작성 예정 

### 8-4. 파이프라인 다이어그램
 
<img width="700" alt="제목 없는 다이어그램-3단계_Continuous Deployment drawio (2)" src="https://github.com/user-attachments/assets/fc0e0792-c82b-46bb-813c-cdd4f963db8d" />


---

### 9. 배포 시나리오

### 9-1. 커밋부터 프로덕션 배포까지

개발자가 로그인 기능을 개발하여 프로덕션에 배포하는 과정을 예시로 설명한다.

**Step 1: 로컬 개발**

개발자는 `feature/login` 브랜치를 생성하여 로그인 기능을 개발한다. 로컬에서 단위 테스트를 수행하여 기본적인 동작을 확인한 뒤 커밋한다.

```bash
$ git checkout -b feature/login
# 로그인 기능 개발...
$ git add .
$ git commit -m "feat: 로그인 기능 구현"
$ git push origin feature/login
```

**Step 2: develop 브랜치로 PR 생성 및 머지**

GitHub에서 `feature/login` → `develop` 브랜치로 PR을 생성한다. PR 생성 시 CI 파이프라인이 자동 실행되어 빌드, 테스트, 정적 분석을 수행한다. CI가 통과하고 코드 리뷰가 완료되면 develop 브랜치로 머지한다.

머지와 동시에 CD 파이프라인이 트리거되어 개발 서버에 자동 배포된다. 배포 완료 후 Health Check가 수행되고, 성공 시 Discord로 알림이 발송된다.

```
[Discord 알림]
✅ 개발 서버 배포 성공
app-20260114-1430.jar
```

**Step 3: 개발 서버에서 통합 테스트**

개발 서버에서 로그인 기능이 다른 기능들과 정상적으로 연동되는지 확인한다. API 호출 테스트, 프론트엔드 연동 테스트 등을 수행한다.

**Step 4: release 브랜치로 PR 생성 및 머지**

개발 서버 검증이 완료되면 `develop` → `release` 브랜치로 PR을 생성한다. CI 통과 후 머지하면 스테이징 서버에 자동 배포된다.

**Step 5: 스테이징 서버에서 QA**

스테이징 서버에서 QA를 수행한다. 실제 운영 환경과 동일한 조건에서 로그인 기능의 정상 동작을 최종 확인한다. 버그가 발견되면 release 브랜치에서 수정 후 다시 배포한다.

**Step 6: main 브랜치로 PR 생성 및 프로덕션 배포**

QA가 완료되면 `release` → `main` 브랜치로 PR을 생성한다. 권한자가 PR을 승인하고 머지하면 프로덕션 서버에 자동 배포된다.

```
[Discord 알림]
✅ 프로덕션 배포 성공
app-20260114-1800.jar
```

**Step 7: 프로덕션 모니터링**

배포 직후 30분간 집중 모니터링을 수행한다. 로그에서 에러가 발생하지 않는지, API 응답 시간이 정상인지 확인한다.

```bash
# 로그 실시간 확인
$ tail -f backend.log | grep -i error
```

---

### 9-2. 롤백 시나리오

프로덕션 배포 후 문제가 발생한 경우의 대응 과정이다.

**상황: 로그인 기능 배포 후 500 에러 발생**

프로덕션 배포 30분 후, 사용자로부터 로그인이 안 된다는 문의가 접수되었다. 로그를 확인해보니 `NullPointerException`이 발생하고 있다.

**Step 1: 장애 인지 및 판단**

로그에서 에러 빈도와 영향 범위를 파악한다. 로그인 기능 전체가 동작하지 않는 심각한 상황으로 판단되면 즉시 롤백을 결정한다.

```bash
# 에러 로그 확인
$ tail -100 backend.log | grep -i exception
java.lang.NullPointerException: Cannot invoke method on null object
    at com.example.login.LoginService.authenticate(LoginService.java:45)
```

**Step 2: 롤백 실행**

현재 버전을 종료하고 이전 안정 버전으로 롤백한다.

```bash
# 현재 프로세스 종료
$ pkill -f "app-.*\.jar"

# 이전 버전 확인
$ ls -lt /home/ubuntu/backend/app-*.jar
-rw-r--r-- 1 ubuntu ubuntu 45M Jan 14 18:00 app-20260114-1800.jar  # 현재 (문제)
-rw-r--r-- 1 ubuntu ubuntu 44M Jan 14 14:30 app-20260114-1430.jar  # 이전 (안정)

# 이전 버전 실행
$ nohup java -jar app-20260114-1430.jar > backend.log 2>&1 &

# Health Check
$ curl http://localhost:8080/api/health
{"status":"UP"}
```

**Step 3: 롤백 완료 확인 및 알림**

롤백 후 로그인 기능이 정상 동작하는지 확인한다. 정상 복구되면 팀에 롤백 완료를 알린다.

```
[Discord 알림]
⚠️ 프로덕션 롤백 수행
문제 버전: app-20260114-1800.jar
복구 버전: app-20260114-1430.jar
원인: 로그인 기능 NullPointerException
```

**Step 4: 원인 분석 및 핫픽스**

롤백으로 서비스가 안정화된 후, 문제의 원인을 분석한다. 원인이 파악되면 `hotfix/login-npe` 브랜치에서 수정 후 다시 배포 프로세스를 진행한다.

```bash
$ git checkout -b hotfix/login-npe
# 버그 수정...
$ git commit -m "fix: 로그인 시 null 체크 추가"
$ git push origin hotfix/login-npe
```

핫픽스는 release 브랜치가 아닌 main 브랜치에서 분기하여 작업하고, 수정 완료 후 main과 develop 브랜치 모두에 머지한다.

**Step 5: 재배포 및 모니터링**

핫픽스 배포 후 1시간 동안 집중 모니터링을 수행하여 동일한 문제가 재발하지 않는지 확인한다.

---