# 1. 요약

본 문서는 사전 모의 데이터베이스 마이그레이션과 운영 환경에서의 데이터베이스 마이그레이션 진행 과정 및 결과 분석을 포함합니다. 개발 환경에서 모의 데이터베이스 마이그레이션을 진행한 뒤 진행 과정에서 겪은 시행 착오를 바탕으로 계획을 개선해 운영 환경에서의 데이터베이스 마이그레이션을 진행하였습니다. 

# 2. 모의 마이그레이션 진행 과정 및 결과 분석

## 2.1. 모의 마이그레이션 진행 계획

1. 스크립트를 통한 **지속적** 부하 주입 및 더미데이터 생성
2. VPC peering 수행
    1. 라우팅 테이블 양쪽에 서로의 CIDR 추가
    2. RDS 3306 인바운드를 EC2 VPC CIDR로 설정
3. **전체 데이터 로드 (Full Load):** develop (V1 EC2 MySQL) → develop (V2 AWS RDS) 1차 이관
    1. EC2 dump 스냅샷 생성 
    2. dump binlog 좌표 확인
    3. RDS에 dump 복원
4.  **변경분 지속 복제 (CDC):** Full Load 이후 발생하는 추가/수정/삭제 데이터를 Binlog를 통해 실시간 동기화
    1. RDS에 external master 설정 
    2. 연결 상태 확인 (rds lag 값 0 확인)
5.  **컷오버 (Cut-over):** 앱의 DB 연결 주소(Endpoint)를 기존 EC2에서 새 RDS로 변경하여 트래픽 전환
    1. 앱 쓰기 중단 
        1. app stop
        2. lock 설정
    2. rds lag 값 0 확인
    3. 앱 DB 엔드포인트 RDS로 변경 
    4. 쓰기 개재
        1. lock 해제 
        
        ii. app start
        
6. 복제 중단
7. 데이터베이스 정합성 검증: 마이그레이션 전후의 테이블별 레코드 수(Count) 비교, 주요 데이터 샘플링 검증

## 2.2. 모의 마이그레이션 진행

### 1. 스크립트를 통한 **지속적** 부하 주입 및 더미데이터 생성

스크립트를 통한 지속적인 부하 주입

- 부하 스크립트
    
    ```jsx
    /**
     * migration-traffic.js
     *
     * 무중단 DB 마이그레이션 테스트용 지속 트래픽 생성기.
     * 읽기/쓰기를 혼합하여 실제 서비스와 유사한 부하를 만들고,
     * 마이그레이션 수행 중 에러율 변화를 관찰할 수 있다.
     *
     * Usage:
     *   LOADTEST_SECRET='...' \
     *   TARGET_BASE_URL=http://127.0.0.1:8080 \
     *   VUS=10 DURATION=10m THINK_TIME_MS=100 \
     *     k6 run scripts/migration-traffic.js
     */
    
    import http from 'k6/http';
    import { sleep, check } from 'k6';
    import { Counter, Trend, Rate } from 'k6/metrics';
    import { textSummary } from 'https://jslib.k6.io/k6-summary/0.1.0/index.js';
    
    import { vus, duration, thinkTimeMs, getBaseUrl } from './lib/config.js';
    import { getTokenOrRefresh, pickTokenForVu } from './lib/auth.js';
    import { getJson, postJson, patchJson, authHeaders } from './lib/http.js';
    
    const resumeBytes = open('../fixtures/resume.pdf', 'b');
    const portfolioBytes = open('../fixtures/portfolio.pdf', 'b');
    
    // 실제 유저처럼 think time에 랜덤 편차를 준다 (50%~150%)
    function randomThink() {
      const base = thinkTimeMs();
      const jitter = base * (0.5 + Math.random());
      return jitter / 1000;
    }
    
    // 타임스탬프 포맷 (KST)
    function kstNow() {
      const d = new Date(Date.now() + 9 * 3600 * 1000);
      return d.toISOString().replace('T', ' ').substring(0, 19);
    }
    
    // -- custom metrics --
    const writeErrors = new Counter('write_errors');
    const readErrors = new Counter('read_errors');
    const writeLatency = new Trend('write_latency', true);
    const readLatency = new Trend('read_latency', true);
    const errorRate = new Rate('error_rate');
    
    export const options = {
      scenarios: {
        readers: {
          executor: 'constant-vus',
          vus: Math.max(1, Math.floor(vus() * 0.0)),
          duration: duration(),
          exec: 'readTraffic',
        },
        writers: {
          executor: 'constant-vus',
          vus: Math.max(1, Math.ceil(vus() * 1.0)),
          duration: duration(),
          exec: 'writeTraffic',
        },
      },
    
      systemTags: ['status', 'method', 'name', 'group', 'scenario'],
      summaryTrendStats: ['count', 'avg', 'min', 'med', 'max', 'p(90)', 'p(95)', 'p(99)'],
    
      thresholds: {
        'http_req_duration{api:job-postings.list}': ['max>=0'],
        'http_req_duration{api:job-postings.analyze}': ['max>=0'],
        'http_req_duration{api:job-postings.confirm}': ['max>=0'],
        'http_req_duration{api:applications.apply}': ['max>=0'],
        'http_req_duration{api:applications.request-analyses}': ['max>=0'],
        'http_req_duration{api:applications.get-analysis}': ['max>=0'],
        'http_req_failed{api:job-postings.list}': ['rate>=0'],
        'http_req_failed{api:job-postings.analyze}': ['rate>=0'],
        'http_req_failed{api:job-postings.confirm}': ['rate>=0'],
        'http_req_failed{api:applications.apply}': ['rate>=0'],
        'http_req_failed{api:applications.request-analyses}': ['rate>=0'],
        'http_req_failed{api:applications.get-analysis}': ['rate>=0'],
      },
    };
    
    // summary: k6 기본 텍스트 + 커스텀 메트릭 강조
    export function handleSummary(data) {
      const lines = [];
      lines.push('\n========== MIGRATION TEST SUMMARY ==========\n');
    
      // 커스텀 메트릭 출력
      const metrics = [
        ['write_errors', data.metrwwwwwics?.write_errors?.values?.count],
        ['read_errors', data.metrics?.read_errors?.values?.count],
        ['error_rate', data.metrics?.error_rate?.values?.rate],
        ['write_latency p(95)', data.metrics?.write_latency?.values?.['p(95)']],
        ['read_latency p(95)', data.metrics?.read_latency?.values?.['p(95)']],
      ];
    
      for (const [name, value] of metrics) {
        if (value !== undefined && value !== null) {
          const display = name.includes('rate') ? `${(value * 100).toFixed(2)}%` :
                          name.includes('latency') ? `${value.toFixed(2)}ms` :
                          String(value);
          lines.push(`  ${name}: ${display}`);
        }
      }
    
      // API별 에러 카운트
      lines.push('\n--- API Error Breakdown ---');
      const apis = [
        'job-postings.list', 'job-postings.analyze', 'job-postings.confirm',
        'applications.apply', 'applications.request-analyses', 'applications.get-analysis',
      ];
      for (const api of apis) {
        const failed = data.metrics?.[`http_req_failed{api:${api}}`]?.values;
        const dur = data.metrics?.[`http_req_duration{api:${api}}`]?.values;
        const count = dur?.count ?? 0;
        const failRate = failed?.rate ?? 0;
        const p95 = dur?.['p(95)'] ?? 0;
        lines.push(`  ${api}: ${count} reqs, fail ${(failRate * 100).toFixed(2)}%, p95 ${p95.toFixed(0)}ms`);
      }
    
      lines.push('\n============================================\n');
    
      return {
        stdout: lines.join('\n') + '\n' + textSummary(data, { indent: '  ', enableColors: true }),
      };
    }
    
    export function setup() {
      console.log(`[${kstNow()}] === Migration traffic test started ===`);
      return getTokenOrRefresh();
    }
    
    export function teardown() {
      console.log(`[${kstNow()}] === Migration traffic test finished ===`);
    }
    
    // 에러 로깅 헬퍼
    function logError(api, status, vuId, iter) {
      console.error(`[${kstNow()}] ERROR ${api} status=${status} vu=${vuId} iter=${iter}`);
    }
    
    // ============================================================
    // 읽기 시나리오
    // ============================================================
    export function readTraffic(data) {
      const baseUrl = getBaseUrl();
      const token = pickTokenForVu(data);
    
      const page = Math.floor(Math.random() * 5);
      const listRes = getJson(
        `${baseUrl}/api/v1/job-postings?size=20&page=${page}&status=OPEN&sort=DEADLINE_ASC`,
        {
          ...authHeaders(token),
          tags: { api: 'job-postings.list', name: 'job-postings.list' },
        }
      );
    
      readLatency.add(listRes.timings.duration);
      const ok = check(listRes, {
        'job-postings.list status 200': (r) => r.status === 200,
      });
    
      if (!ok) {
        readErrors.add(1);
        errorRate.add(1);
        logError('job-postings.list', listRes.status, __VU, __ITER);
      } else {
        errorRate.add(0);
      }
    
      sleep(randomThink());
    }
    
    // ============================================================
    // 쓰기 시나리오
    // ============================================================
    export function writeTraffic(data) {
      const baseUrl = getBaseUrl();
      const token = pickTokenForVu(data);
    
      // 1) 공고 분석 (POST)
      const uniqueUrl = `https://example.com/jobs/migration-test/k6-${__VU}-${__ITER}-${Date.now()}`;
      const analyzeRes = postJson(
        `${baseUrl}/api/v1/job-postings`,
        { url: uniqueUrl },
        {
          ...authHeaders(token),
          tags: { api: 'job-postings.analyze', name: 'job-postings.analyze' },
        }
      );
    
      writeLatency.add(analyzeRes.timings.duration);
      const analyzeOk = check(analyzeRes, {
        'job-postings.analyze status 200': (r) => r.status === 200,
      });
    
      if (!analyzeOk) {
        writeErrors.add(1);
        errorRate.add(1);
        logError('job-postings.analyze', analyzeRes.status, __VU, __ITER);
        sleep(randomThink());
        return;
      }
      errorRate.add(0);
    
      const jobMasterId = analyzeRes.json()?.data?.jobMasterId;
      if (!jobMasterId) {
        sleep(randomThink());
        return;
      }
    
      sleep(randomThink());
    
      // 2) 공고 등록 (PATCH)
      const confirmRes = patchJson(
        `${baseUrl}/api/v1/job-postings/${jobMasterId}`,
        { registrationStatus: 'CONFIRMED' },
        {
          ...authHeaders(token),
          tags: { api: 'job-postings.confirm', name: 'job-postings.confirm' },
        }
      );
    
      writeLatency.add(confirmRes.timings.duration);
      const confirmOk = check(confirmRes, {
        'job-postings.confirm status 200': (r) => r.status === 200,
      });
    
      if (!confirmOk) {
        writeErrors.add(1);
        errorRate.add(1);
        logError('job-postings.confirm', confirmRes.status, __VU, __ITER);
      } else {
        errorRate.add(0);
      }
    
      sleep(randomThink());
    
      // 3) 지원서 제출 (multipart POST)
      const formData = {
        jobPostingId: String(jobMasterId),
        resume: http.file(resumeBytes, `resume-${__VU}-${__ITER}.pdf`, 'application/pdf'),
      };
      if (portfolioBytes) {
        formData.portfolio = http.file(portfolioBytes, `portfolio-${__VU}-${__ITER}.pdf`, 'application/pdf');
      }
    
      const applyRes = http.post(`${baseUrl}/api/v1/applications`, formData, {
        headers: { Authorization: `Bearer ${token}` },
        tags: { api: 'applications.apply', name: 'applications.apply' },
      });
    
      writeLatency.add(applyRes.timings.duration);
      const applyOk = check(applyRes, {
        'applications.apply status 200': (r) => r.status === 200,
      });
    
      if (!applyOk) {
        writeErrors.add(1);
        errorRate.add(1);
        logError('applications.apply', applyRes.status, __VU, __ITER);
        sleep(randomThink());
        return;
      }
      errorRate.add(0);
    
      const applicationId = applyRes.json()?.data;
      if (!applicationId) {
        sleep(randomThink());
        return;
      }
    
      sleep(randomThink());
    
      // 4) AI 평가 요청 (POST)
      const evalRes = postJson(
        `${baseUrl}/api/v1/applications/${applicationId}/analyses`,
        { analysis_type: 'EVALUATION' },
        {
          ...authHeaders(token),
          tags: { api: 'applications.request-analyses', name: 'applications.request-analyses' },
          responseCallback: http.expectedStatuses(200, 202, 409),
        }
      );
    
      writeLatency.add(evalRes.timings.duration);
      const evalOk = check(evalRes, {
        'applications.request-analyses status ok': (r) => [200, 202, 409].includes(r.status),
      });
    
      if (!evalOk) {
        writeErrors.add(1);
        errorRate.add(1);
        logError('applications.request-analyses', evalRes.status, __VU, __ITER);
      } else {
        errorRate.add(0);
      }
    
      sleep(randomThink());
    
      // 5) 결과 조회 (GET) — 짧게 polling
      const maxAttempts = parseInt(__ENV.EVAL_POLL_ATTEMPTS || '5', 10);
      const intervalMs = parseInt(__ENV.EVAL_POLL_INTERVAL_MS || '500', 10);
    
      for (let i = 0; i < maxAttempts; i++) {
        const res = http.get(`${baseUrl}/api/v1/applications/${applicationId}/analyses`, {
          headers: { Authorization: `Bearer ${token}` },
          tags: { api: 'applications.get-analysis', name: 'applications.get-analysis' },
        });
    
        readLatency.add(res.timings.duration);
        const pollOk = check(res, {
          'applications.get-analysis status 200': (r) => r.status === 200,
        });
    
        if (!pollOk) {
          readErrors.add(1);
          errorRate.add(1);
          logError('applications.get-analysis', res.status, __VU, __ITER);
        } else {
          errorRate.add(0);
          const overall = res.json()?.data?.overallScore;
          if (overall !== undefined && overall !== null) break;
        }
    
        sleep(intervalMs / 1000);
      }
    
      sleep(randomThink());
    }
    
    ```
    
- 부하 결과 (1분간 주입시)
    
    ```jsx
    
             /\      Grafana   /‾‾/  
        /\  /  \     |\  __   /  /   
       /  \/    \    | |/ /  /   ‾‾\ 
      /          \   |   (  |  (‾)  |
     / __________ \  |_|\_\  \_____/ 
    
         execution: local
            script: scripts/migration-traffic.js
            output: -
    
         scenarios: (100.00%) 2 scenarios, 16 max VUs, 1m30s max duration (incl. graceful stop):
                  * readers: 1 looping VUs for 1m0s (exec: readTraffic, gracefulStop: 30s)
                  * writers: 15 looping VUs for 1m0s (exec: writeTraffic, gracefulStop: 30s)
    
    INFO[0000] [2026-02-24 11:40:23] === Migration traffic test started ===  source=console
    INFO[0061] [2026-02-24 11:41:25] === Migration traffic test finished ===  source=console
    
    ========== MIGRATION TEST SUMMARY ==========
    
      error_rate: 0.00%
      write_latency p(95): 196.00ms
      read_latency p(95): 113.89ms
    
    --- API Error Breakdown ---
      job-postings.list: 162 reqs, fail 0.00%, p95 124ms
      job-postings.analyze: 490 reqs, fail 0.00%, p95 141ms
      job-postings.confirm: 490 reqs, fail 0.00%, p95 115ms
      applications.apply: 490 reqs, fail 0.00%, p95 247ms
      applications.request-analyses: 490 reqs, fail 0.00%, p95 112ms
      applications.get-analysis: 490 reqs, fail 0.00%, p95 109ms
    
    ============================================
    
          █ setup
    
          checks....................................: 100.00% ✓ 2613      ✗ 0   
          data_received.............................: 2.6 MB  42 kB/s
          data_sent.................................: 1.7 MB  28 kB/s
          error_rate................................: 0.00%   ✓ 0         ✗ 2612
          http_req_blocked..........................: count=2613 avg=105.63µs min=1µs      med=12µs     max=17.7ms   p(90)=19µs     p(95)=23µs     p(99)=82.75µs 
          http_req_connecting.......................: count=2613 avg=90.96µs  min=0s       med=0s       max=17.64ms  p(90)=0s       p(95)=0s       p(99)=0s      
          http_req_duration.........................: count=2613 avg=72.88ms  min=16.27ms  med=49.09ms  max=478.89ms p(90)=145.04ms p(95)=186.18ms p(99)=258.44ms
          ✓ { api:applications.apply }..............: count=490  avg=155.61ms min=96.4ms   med=141.86ms max=419.47ms p(90)=220.05ms p(95)=247.43ms p(99)=284.15ms
          ✓ { api:applications.get-analysis }.......: count=490  avg=41.09ms  min=16.27ms  med=23.73ms  max=308.12ms p(90)=99.11ms  p(95)=108.55ms p(99)=127.05ms
          ✓ { api:applications.request-analyses }...: count=490  avg=46.58ms  min=20.18ms  med=28.12ms  max=246.4ms  p(90)=105.86ms p(95)=112.4ms  p(99)=132.28ms
          ✓ { api:job-postings.analyze }............: count=490  avg=77.48ms  min=41.59ms  med=56.11ms  max=478.89ms p(90)=128.5ms  p(95)=141.06ms p(99)=176.48ms
          ✓ { api:job-postings.confirm }............: count=490  avg=46.15ms  min=21.2ms   med=28.16ms  max=307.59ms p(90)=105.11ms p(95)=114.75ms p(99)=137.16ms
          ✓ { api:job-postings.list }...............: count=162  avg=65.12ms  min=32.76ms  med=43.19ms  max=351.75ms p(90)=116.98ms p(95)=123.6ms  p(99)=135.06ms
          http_req_failed...........................: 0.00%   ✓ 0         ✗ 2613
          ✓ { api:applications.apply }..............: 0.00%   ✓ 0         ✗ 490 
          ✓ { api:applications.get-analysis }.......: 0.00%   ✓ 0         ✗ 490 
          ✓ { api:applications.request-analyses }...: 0.00%   ✓ 0         ✗ 490 
          ✓ { api:job-postings.analyze }............: 0.00%   ✓ 0         ✗ 490 
          ✓ { api:job-postings.confirm }............: 0.00%   ✓ 0         ✗ 490 
          ✓ { api:job-postings.list }...............: 0.00%   ✓ 0         ✗ 162 
          http_req_receiving........................: count=2613 avg=297.95µs min=11µs     med=127µs    max=100.62ms p(90)=273µs    p(95)=454.79µs p(99)=2.72ms  
          http_req_sending..........................: count=2613 avg=55.58µs  min=5µs      med=45µs     max=4.3ms    p(90)=74µs     p(95)=93µs     p(99)=197.51µs
          http_req_tls_handshaking..................: count=2613 avg=0s       min=0s       med=0s       max=0s       p(90)=0s       p(95)=0s       p(99)=0s      
          http_req_waiting..........................: count=2613 avg=72.53ms  min=16.17ms  med=48.77ms  max=478.77ms p(90)=144.82ms p(95)=186.08ms p(99)=258.34ms
          http_reqs.................................: 2613    42.213537/s
          iteration_duration........................: count=652  avg=1.49s    min=186.38ms med=1.77s    max=2.57s    p(90)=2.11s    p(95)=2.23s    p(99)=2.38s   
          iterations................................: 652     10.53319/s
          read_latency..............................: count=652  avg=47.06ms  min=16.27ms  med=32.49ms  max=351.75ms p(90)=106.59ms p(95)=113.88ms p(99)=133.17ms
          vus.......................................: 7       min=7       max=16
          vus_max...................................: 16      min=16      max=16
    
    running (1m01.9s), 00/16 VUs, 652 complete and 0 interrupted iterations
    readers ✓ [======================================] 1 VUs   1m0s
    writers ✓ [======================================] 15 VUs  1m0s
    ```
    

**트래픽 구성**

| 시나리오 | VU 비율 | 설명 |
| --- | --- | --- |
| writers | 100% (15 VUs) | 쓰기 중심 트래픽 |
| readers | 최소 1 VU | 읽기 트래픽 |

**트래픽 요약**

| 지표 | 값 |
| --- | --- |
| 총 요청 수 | 2,613 |
| RPS (초당 요청 수) | 42.2 req/s |
| TPS (초당 트랜잭션 수) | 10.5 iter/s |
| 에러율 | 0.0% |
| 테스트 시간 | 1분 1.9초 |

마이그레이션 동안 위와 같은 부하가 지속적으로 주입되도록 했습니다. 

### 2. VPC peering 수행

aws 콘솔에서 수동으로 vpc 피어링을 진행했습니다. 

### **3. 데이터** 1차 이관 (Full load)

V1 develop 서버의 EC2 MySQL 데이터를 V2 develop RDS로 데이터를 이관합니다. 

1. 스크립트를 통한 **지속적** 부하 주입 및 더미데이터 생성
2. VPC peering 수행
    1. 양쪽의 라우팅 테이블에 서로의 CIDR 추가
    2. RDS 인바운드 3306을 V1 develop VPC로 설정, EC2 인바운드 3306 열기 
    3. VPC 피어링 연결 확인 
        
        ```sql
        nc -zv <RDS endponit> 3306
        ```
        
        ```sql
        Connection to <RDS endpoint> 3306 port [tcp/mysql] succeeded!
        ```
        
3. EC2 데이터베이스 dump 스냅샷 생성 
    
    ```bash
    sudo mysqldump -u root --databases service_db --single-transaction --source-data=2 --routines --triggers --events > /tmp/dump.sql
    ```
    
    1. 결과 확인
        
        ```sql
        ls -lh /tmp/dump.sql
        ```
        
        ```sql
        -rw-rw-r-- 1 ubuntu ubuntu 11M Feb 23 07:19 /tmp/dump.sql
        ```
        
4. dump binlog 좌표 확인
    
    ```sql
    head -30 /tmp/dump.sql | grep "CHANGE MASTER\|CHANGE REPLICATION"
    ```
    
    ```sql
    -- CHANGE MASTER TO MASTER_LOG_FILE='binlog.000004', MASTER_LOG_POS=60271318;
    ```
    
5. RDS에 dump 복원 및 mysql 데이터 1차 이관
    
    ```sql
    mysql -h <RDS endpoint>  -u <db-username> -p < /tmp/dump.sql
    ```
    
6. 이관 확인 
    
    ```sql
    mysql -h [<RDS endpoint>](<RDS endpoint url>/) -u <db-username> -p -e "
    
    SELECT table_name, table_rows
    
    FROM information_schema.tables
    
    WHERE table_schema = 'service_db'
    
    ORDER BY table_rows DESC;
    "
    ```
    
    ```sql
    
    +-----------------------------+------------+
    | TABLE_NAME                  | TABLE_ROWS |
    +-----------------------------+------------+
    | job_master_skills           |      19195 |
    | ai_eval_jobs                |       9380 |
    | application_documents       |       9177 |
    | file_objects                |       9074 |
    | job_applications            |       4664 |
    | job_posts                   |       4608 |
    | ai_applicant_evaluation     |       4602 |
    | job_masters                 |       4602 |
    | users                       |         22 |
    | skills                      |          4 |
    | company_aliases             |          0 |
    | companies                   |          0 |
    | chat_rooms                  |          0 |
    | chat_room_members           |          0 |
    | chat_messages               |          0 |
    | auth_refresh_tokens         |          0 |
    | skill_aliases               |          0 |
    | user_oauth_accounts         |          0 |
    | application_document_parsed |          0 |
    +-----------------------------+------------+
    ```
    

### **4. 변경분 지속 복제 (CDC)**

Full Load 이후 발생하는 추가/수정/삭제 데이터를 Binlog를 통해 실시간 동기화

1. cdc를 위한 복제 유저 생성
    
    ```sql
    sudo mysql -u root -e 'CREATE USER "repl_user"@"%" IDENTIFIED WITH mysql_native_password BY "<비밀번호>"; GRANT REPLICATION SLAVE ON *.* TO "repl_user"@"%"; FLUSH PRIVILEGES;' 
    ```
    
2. RDS 접속 
    
    ```sql
    mysql -h <RDS_ENDPOINT> -u <username> -p
    ```
    
3. RDS에 external master 설정 
    
    ```bash
     CALL mysql.rds_set_external_master(
    	 '172.31.2.249', 
    	 3306, 
    	 'repl_user', 
    	 '<비밀번호>', 
    	 'binlog.000004', 
    	 440229333, 
    	 0);
    ```
    
4. 복제 시작 
    
    ```sql
    CALL mysql.rds_start_replication;
    ```
    
    ```sql
    +-----------------------------------------------------+
    | Message                                             |
    +-----------------------------------------------------+
    | Replication started. Slave is now running normally. |
    +-----------------------------------------------------+
    1 row in set (3.03 sec)
    ```
    

### 5. 컷오버

1. AI 서버를 현재 포트와는 다른 포트로 새 서버를 띄운다. 이때 새 서버가 가리키는 MySQL은 RDS이다.
2. 백엔드 서버를 현재 포트와는 다른 포트(예: 8081)로 새 서버를 띄운다. 이때 새 서버가 가리키는 AI 서버 주소는 새 AI 서버이고 MySQL 역시 새 데이터베이스인 RDS이다. 
3. nginx conf 파일에서 백엔드 서버로의 프록시 서버 포트를 새 서버 포트로 변경한다. 
4. nginx 문법 검사 후 리로드로 변경 사항을 적용한다. (1초 다운타임) 
5. 새로운 AI 서버, 백엔드 서버를 제외한 기존 AI, 백엔드 서버를 종료한다. 

### 6. 결과 확인 및 복제 중단

1. 결과 확인 
    
    ```sql
     CALL mysql.rds_show_replication_status\G
    ```
    
    ```sql
    Seconds_Behind_Master: 0 확인
    ```
    
2. 복제 중단 
    
    ```sql
    # RDS 접속
    CALL mysql.rds_stop_replication();
    CALL mysql.rds_reset_external_master();
    ```
    

## 2.3. 마이그레이션 진행 결과 및 분석

1차 이관, CDC 복제 이후 replication status 확인 결과 Master 서버에 뒤쳐진 값의 개수가 0인 것을 확인해 이관이 성공적으로 진행된 것을 확인할 수 있었습니다. 

```bash
WARN[0027] Request Failed                                error="Patch \"http://54.180.132.65/api/v1/job-postings/256\": EOF"
WARN[0027] Request Failed                                error="Patch \"http://54.180.132.65/api/v1/job-postings/257\": EOF"
ERRO[0027] [2026-02-23 22:38:48] ERROR job-postings.confirm status=0 vu=8 iter=12  source=console
ERRO[0027] [2026-02-23 22:38:48] ERROR job-postings.confirm status=0 vu=5 iter=12  source=console
WARN[0027] Request Failed                                error="Post \"http://54.180.132.65/api/v1/applications/242/analyses\": EOF"
ERRO[0027] [2026-02-23 22:38:48] ERROR applications.request-analyses status=0 vu=7 iter=12  source=console
```

하지만 마이그레이션 과정에서 위 로그에서 보이는 바와 같이 Request Failed 에러가 세 건이 발생한 것을 확인했습니다. 이는 nginx reload 시간 동안 발생한 에러로, 약 1초 동안의 시간 동안 발생한 에러입니다.

약 1초 간 request fail 에러가 발생하였지만, 이는 기존 계획 상의 마이그레이션 방식의 30초 쓰기 중단 발생 상황보다 훨씬 적은 시간 동안의 다운타임을 보였음을 알 수 있었습니다. 1초라는 시간은 무중단에 가까운 작업 결과였다고 판단해 Production 환경 마이그레이션 역시 모의 마이그레이션 방식으로 진행하기로 결정했습니다. 

## 2.4. 개선할 사항

수행 과정에 있어 계획한 마이그레이션 방식의 무중단이라는 조건의 충족되지 않는 부분을 발견하여 컷오버 방식을 개선하여 진행하였습니다. 그 결과 다운타임 시간 1초로 무중단에 가까운 마이그레이션을 마쳤기에, production 환경 마이그레이션 역시 컷오버를 개선한 방식으로 진행하고자 합니다. 해당 방식은 아래의 순서를 따릅니다. 

**컷오버 (Cut-over):** 앱의 DB 연결 주소(Endpoint)를 기존 EC2에서 새 RDS로 변경하여 트래픽 전환

1. AI 서버를 현재 포트와는 다른 포트로 새 서버를 띄운다. 이때 새 서버가 가리키는 MySQL은 RDS이다.
2. 백엔드 서버를 현재 포트와는 다른 포트(예: 8081)로 새 서버를 띄운다. 이때 새 서버가 가리키는 AI 서버 주소는 새 AI 서버이고 MySQL 역시 새 데이터베이스인 RDS이다. 
3. nginx conf 파일에서 백엔드 서버로의 프록시 서버 포트를 새 서버 포트로 변경한다. 
4. nginx 문법 검사 후 리로드로 변경 사항을 적용한다. (1초 다운타임) 
5. 새로운 AI 서버, 백엔드 서버를 제외한 기존 AI, 백엔드 서버를 종료한다. 

# 3. Prod 마이그레이션 진행 과정 및 결과 분석

## 3.1. 마이그레이션 진행 계획 및 준비

### 1. IaC을 통한 V2 Prod 인프라 구성 (VPC, RDS)

### 2. VPC 피어링 확인

### 3. 데이터 1차 이관(Full Load)

1. EC2 데이터베이스 dump 스냅샷 생성 
    1. 결과 확인
2. dump binlog 좌표 확인
3. RDS에 dump 복원 및 mysql 데이터 1차 이관
4. 이관 확인 

### **4. 변경분 지속 복제 (CDC)**

Full Load 이후 발생하는 추가/수정/삭제 데이터를 Binlog를 통해 실시간 동기화

1. cdc를 위한 복제 유저 생성
2. RDS 접속 
3. RDS에 external master 설정 
4. 복제 시작  
    1. 결과 확인 

### 5. 컷오버

1. AI 서버를 현재 포트와는 다른 포트(예: 8001)로 새 서버를 띄운다. 이때 새 서버가 가리키는 MySQL은 RDS이다.
2. 백엔드 서버를 현재 포트와는 다른 포트(예: 8081)로 새 서버를 띄운다. 이때 새 서버가 가리키는 AI 서버 주소는 새 AI 서버이고 MySQL 역시 새 데이터베이스인 RDS이다. 
3. nginx conf 파일에서 백엔드 서버로의 프록시 서버 포트를 새 서버 포트로 변경한다. 
4. nginx 문법 검사 후 리로드로 변경 사항을 적용한다. (1초 다운타임) 

### 6. 결과 확인 및 복제 중단

1. 결과 확인 
2. 복제 중단 
3. 새로운 AI 서버, 백엔드 서버를 제외한 기존 AI, 백엔드 서버를 종료한다. 
4. 기존 EC2 MySQL 종료

## 3.2. 마이그레이션 진행

### 1. IaC을 통한 V2 Prod 인프라 구성 (VPC, RDS)

### 2. VPC 피어링 확인

```sql
nc -zv <RDS endpoint> 3306 -w 5
```

```sql
Connection to <RDS endpoint> (10.x.x.x) 3306 port [tcp/mysql] succeeded!
```

### 3.  데이터 1차 이관(Full Load)

1. EC2 데이터베이스 dump 스냅샷 생성 

```bash
sudo mysqldump -u root --databases service_db --single-transaction --source-data=2 --routines --triggers --events > /tmp/dump.sql
```

1. 결과 확인
    
    ```sql
    ls -lh /tmp/dump.sql
    ```
    
    ```sql
    -rw-rw-r-- 1 ubuntu ubuntu 442K Feb 24 14:03 /tmp/dump.sql
    ```
    

2. dump binlog 좌표 확인

```sql
head -30 /tmp/dump.sql | grep "CHANGE MASTER\|CHANGE REPLICATION"
```

```sql
-- CHANGE MASTER TO MASTER_LOG_FILE='binlog.000003', MASTER_LOG_POS=278472257;
```

1. RDS에 dump 복원 및 mysql 데이터 1차 이관
    
    ```sql
    mysql -h <RDS endpoint>  -u <db-username> -p < /tmp/dump.sql
    ```
    
2. 이관 확인 
    
    ```sql
    mysql -h [<RDS endpoint>](<RDS endpoint url>/) -u <db-username> -p -e "
    
    SELECT table_name, table_rows
    
    FROM information_schema.tables
    
    WHERE table_schema = 'service_db'
    
    ORDER BY table_rows DESC;
    "
    ```
    
    ```sql
    +-----------------------------+------------+
    | TABLE_NAME                  | TABLE_ROWS |
    +-----------------------------+------------+
    | chat_messages               |        131 |
    | job_master_skills           |        119 |
    | skills                      |         83 |
    | file_objects                |         55 |
    | application_documents       |         51 |
    | application_document_parsed |         45 |
    | ai_eval_jobs                |         37 |
    | job_applications            |         37 |
    | ai_applicant_evaluation     |         31 |
    | auth_refresh_tokens         |         24 |
    | chat_room_members           |         22 |
    | users                       |         21 |
    | user_oauth_accounts         |         21 |
    | job_posts                   |         21 |
    | job_masters                 |         21 |
    | company_aliases             |         21 |
    | companies                   |         21 |
    | chat_rooms                  |         11 |
    | flyway_schema_history       |          2 |
    | notifications               |          0 |
    | skill_aliases               |          0 |
    | ai_resume_analysis          |          0 |
    | ai_portfolio_analysis       |          0 |
    | user_withdrawals            |          0 |
    | ai_applicant_comparison     |          0 |
    +-----------------------------+------------+
    ```
    

### **4. 변경분 지속 복제 (CDC)**

Full Load 이후 발생하는 추가/수정/삭제 데이터를 Binlog를 통해 실시간 동기화

1. cdc를 위한 복제 유저 생성
    
    ```sql
    sudo mysql -u root -e 'CREATE USER "repl_user"@"%" IDENTIFIED WITH mysql_native_password BY "<비밀번호>"; GRANT REPLICATION SLAVE ON *.* TO "repl_user"@"%"; FLUSH PRIVILEGES;' 
    ```
    
2. RDS 접속 
    
    ```sql
    mysql -h <RDS_ENDPOINT> -u <username> -p
    ```
    
3. RDS에 external master 설정 
    
    ```bash
     CALL mysql.rds_set_external_master(
    	 '10.0.1.167', 
    	 3306,
    	 'repl_user', 
    	 '<비밀번호>', 
    	 'binlog.000003', 
    	 278472257, 
    	 0);
    ```
    
4. 복제 시작  
    
    ```sql
    CALL mysql.rds_start_replication;
    ```
    
    ```sql
    +-----------------------------------------------------+
    | Message                                             |
    +-----------------------------------------------------+
    | Replication started. Slave is now running normally. |
    +-----------------------------------------------------+
    1 row in set (3.04 sec)
    ```
    
    1. 결과 확인 
        
        ```sql
        SHOW REPLICA STATUS\G
        ```
        
        ```sql
        Seconds_Behind_Source: 0 확인
        ```
        

### 5. 컷오버

1. AI 서버를 현재 포트와는 다른 포트(예: 8001)로 새 서버를 띄운다. 이때 새 서버가 가리키는 MySQL은 RDS이다.
    
    ```sql
    nohup uv run uvicorn api.main:app --host 0.0.0.0 --port 8001 > ai_new.log 2>&1 &
    ```
    
2. 백엔드 서버를 현재 포트와는 다른 포트(예: 8081)로 새 서버를 띄운다. 이때 새 서버가 가리키는 AI 서버 주소는 새 AI 서버이고 MySQL 역시 새 데이터베이스인 RDS이다. 
    
    ```sql
    set -a && source .env && set +a && nohup java -Dspring.profiles.active=prod -Dserver.port=8081 -Dmanagement.server.port=9102 -jar app-20260213-130902.jar > be_new.log 2>&1 &
    ```
    
3. nginx conf 파일에서 백엔드 서버로의 프록시 서버 포트를 새 서버 포트로 변경한다. 
    
    ```sql
    sudo vi /etc/nginx/conf.d/default.conf 
    ```
    
    ```sql
    proxy_pass [http://127.0.0.1:808](http://127.0.0.1:8081/)0; → proxy_pass [http://127.0.0.1:8081](http://127.0.0.1:8081/); 
    ```
    
4. nginx 문법 검사 후 리로드로 변경 사항을 적용한다. (1초 다운타임) 
    
    ```sql
    sudo nginx -t && sudo nginx -s reload
    ```
    
    ```sql
    nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
    nginx: configuration file /etc/nginx/nginx.conf test is successful
    ```
    

### 6. 결과 확인 및 복제 중단

1. 결과 확인 
    
    서비스에 접속하여 테스트해 본 결과 데이터가 정상적으로 이관되었으며 정상 동작함을 확인하였습니다. 아래 명령어를 통한 확인 결과에서 역시 replica가 뒤쳐지지 않고 트래킹하고 있음을 확인했습니다. 
    
    ```sql
    SHOW REPLICA STATUS\G
    ```
    
    ```sql
    Seconds_Behind_Source: 0 확인
    ```
    
2. 복제 중단 
    
    ```sql
    CALL mysql.rds_stop_replication();
    ```
    
    ```sql
    +-------------------------------+
    | Message                       |
    +-------------------------------+
    | Slave is now down or disabled |
    +-------------------------------+
    1 row in set (3.02 sec)
    
    Query OK, 0 rows affected (3.02 sec)
    
    mysql> CALL mysql.rds_reset_external_master;
    +----------------------+
    | message              |
    +----------------------+
    | Slave has been reset |
    +----------------------+
    1 row in set (0.06 sec)
    
    Query OK, 0 rows affected (0.06 sec)
    ```
    
    ```sql
    CALL mysql.rds_reset_external_master();
    ```
    
3. 새로운 AI 서버, 백엔드 서버를 제외한 기존 AI, 백엔드 서버를 종료한다. 
4. 기존 EC2 MySQL 종료
    
    ```sql
    sudo systemctl stop mysql
    ```
    

## 3.3. 마이그레이션 진행 결과 및 분석

마이그레이션 종료 후 서비스에 접속해 정상 동작 여부를 테스트해 본 결과 정상적으로 동작함을 확인하였습니다. 전체 작업 시간 2시간 15분 중 중단 시간은 nginx 리로드 시간 1초로 SLO 범위 내(99.99%, 월 4분) 다운타임으로, 무중단 마이그레이션에 성공했다고 판단했습니다.