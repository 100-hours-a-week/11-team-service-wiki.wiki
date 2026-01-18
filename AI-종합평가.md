# **배경 (Background)**

### 프로젝트 목표(Objective)

- 사용자가 등록한 이력서/포트폴리오(PDF) 를 기반으로, 사용자가 선택한 채용공고(job_posting) 의 평가 기준에 맞춰 AI가 적합도 점수(0–100) 를 산출한다.
- 점수 및 세부 역량 점수를 제공하여 사용자가 해당 공고에 대한 준비 수준 을 객관적으로 파악할 수 있게 한다.
- 산출된 점수를 채팅방 생성/참여 기준 으로 활용하여 동일 목표·유사 준비 수준 사용자 간 면접스터디 품질을 높인다.

### 문제 정의 (Problem)

- 이력서/포트폴리오는 PDF 형태의 비정형 문서라, 공고별 요구 역량에 맞춘 일관된 평가 가 어렵다.
- 사용자는 “내 서류가 이 공고에 얼마나 맞는지”를 정량적으로 판단 하기 어렵고, 스터디 참여 기준도 주관적으로 흐를 수 있다.
- 점수/기준이 없으면 서로 다른 준비 수준이 섞여 스터디 효율이 낮아지고 만족도·지속성이 떨어질 수 있다.

### 가설 (Hypothesis)

사용자가 등록한 PDF(이력서/포트폴리오)를 채용공고 기준에 맞춰 AI가 평가해 종합 점수 + 역량별 점수 + 피드백 을 생성하면

- 사용자는 공고 단위로 준비 수준을 명확히 이해할 수 있다.
- 채팅방 참여 조건을 공정하게 설정하여 목표/수준이 맞는 사용자끼리 효율적인 면접스터디가 가능해질 것이다.

# **목표가 아닌 것 (Non-goals) (Optional)**

- **채용 프로세스 전반의 관리**
    - 지원 현황 추적, 전형 단계 관리, 합격/불합격 처리 등 채용 운영 기능은 다루지 않는다.
- **결과의 예측·판단 주체 역할**
    - 평가 점수는 참고 지표일 뿐, 합격 가능성이나 결과를 단정·판단하지 않는다.
- **사용자 간 자동 연결 로직**
    - 점수를 활용한 추천, 자동 매칭, 그룹 구성 알고리즘은 포함하지 않는다.
- **AI 판단 과정의 세부 통제**
    - 평가 요청의 트리거와 결과 전달만 담당하며 문서 해석·비교·점수 산출 과정의 세부 로직은 외부 AI 시스템의 책임 범위로 둔다.

# **설계 및 기술 자료 (Architecture and Technical Documentation)**

## **데이터베이스 스키마 (ERD)**

- **주요 테이블**
    
    1) AI 작업/상태 도메인
    
    - `ai_eval_jobs`: AI 분석/평가 요청 작업 단위(상태 PENDING~FAILED) 트래킹
    
    2) AI 분석 결과 도메인 (지원 1건 기준 결과 저장)
    
    - `ai_applicant_evaluation`: 지원자 종합 평가 결과(총점/한줄평/상세피드백/세부점수)
- **핵심 관계**
    - `job_applications (1) : ai_eval_jobs (N)`
        - 하나의 지원에 대해 여러 종합평가 요청 이력이 존재할 수 있음
            
            (재평가, 재시도, 모델 변경 등)
            
    - `users (1) : ai_eval_jobs (N)`
        - 한 명의 사용자는 여러 종합평가를 요청할 수 있음
    - `job_applications (1) : ai_applicant_evaluation (0..1)`
        - 하나의 지원은 최신 종합평가 결과 1건만 유지
        - 재평가 시 기존 row를 UPDATE하는 구조
## **API 명세**
<img width="803" height="279" alt="image" src="https://github.com/user-attachments/assets/ec6af03e-eee9-4066-b36a-8ecb8448c79f" />


### AI 종합분석 요청 API

- **API 명세**
    - `POST /api/v1/applications/{applicationId}/analyses`
- **권한**
    - 로그인한 사용자
- **구현 상세**
    - **요청 (Headers)**
        - `Authorization: Bearer {accessToken}`
            - 누락/만료/검증 실패 시 `401 UNAUTHORIZED` 반환
    - **요청 (Path Param)**
        - `applicationId`(필수): 지원서 ID
            - 숫자(BIGINT) 형식 아니면 `400 BAD_REQUEST` 반환
    - **요청 (Request Body)**
        - `analysis_type`(필수): 분석 타입
            - 허용값: `EVALUATION` (v1은 종합평가만)
            - 누락/허용값 외 값이면 `400 BAD_REQUEST` 반환
        - 참고: v1에서 “이력서/포트폴리오 단독 분석”은 제외
- **처리 로직**
    1. 인증 토큰 검증 및 사용자 식별
        - AccessToken 검증 실패 시 `401 UNAUTHORIZED` 반환
    2. Path Param 유효성 검증
        - `applicationId` BIGINT 형식 오류 시 `400 BAD_REQUEST` 반환
    3. Request Body 유효성 검증
        - `analysis_type` 누락/허용값 외 값이면 `400 BAD_REQUEST` 반환
        - `analysis_type != EVALUATION`이면 `400 BAD_REQUEST` 반환
    4. 지원서(application) 존재/권한 검증
        - `job_applications`에서 `application_id = applicationId` 조회
        - 미존재 또는 `deleted_at IS NOT NULL`이면 `404 APPLICATION_NOT_FOUND` 반환
        - `job_applications.user_id != userId`이면 `403 FORBIDDEN` 반환
    5. 선행 조건 검증 (평가 가능 상태 확인)
        - `resume_file_id`가 NULL이면 `404 NOT FOUND` 반환
        - `portfolio_file_id`가 NULL이면 `404 NOT FOUND` 반환
    6. 중복 요청/상태 검증 (멱등/중복 방지)
        - `ai_eval_jobs`에서 `application_id=applicationId AND analysis_type=EVALUATION` 최신 1건 조회
        - 이미 `status=PROCESSING`이면
            - 재요청 차단 정책: `409 CONFLICT`
        - 이미 `status=COMPLETED`이면 기존 결과를 즉시 반환(200)
    7. AI 분석 작업 등록 요청 (AI 팀 호출)
        - 우리 백엔드가 AI 팀 API를 호출해서 “평가 작업 생성/수행”을 위임
        - 호출 API: `POST /api/v1/applicant/evaluate`
    8. DB 저장 (작업 레코드 생성/갱신)
        - `ai_eval_jobs`에 작업 생성
            - `application_id`
            - `analysis_type=EVALUATION`
            - `requested_by`
            - `status=PROCESSING`
        - 실패 시 `500 INTERNAL_SERVER_ERROR` 반환
    9. 응답 반환
    - 비동기 구조이므로  `202 ACCEPTED` 반환

### AI 작업 상태 조회 API

- **API 명세**
    - `GET /api/v1/applications/{eval_job_id}`
- **권한**
    - 로그인한 사용자
- **구현 상세**
    - **요청 (Headers)**
        - `Authorization: Bearer {accessToken}`
            - 누락/만료/검증 실패 시 `401 UNAUTHORIZED` 반환
    - **요청 (Path Param)**
        - `eval_job_id`(필수): AI 작업 ID
            - 숫자(BIGINT) 형식 아니면 `400 BAD_REQUEST` 반환
                - 응답 예시 코드: `INVALID_EVAL_JOB_ID`
- **처리 로직**
    1. 인증 토큰 검증 및 사용자 식별
        - AccessToken 검증 실패 시 `401 UNAUTHORIZED` 반환
    2. Path Param 유효성 검증
        - `eval_job_id` BIGINT 형식 오류 시 `400 BAD_REQUEST` 반환
            - `code = INVALID_EVAL_JOB_ID`
    3. AI 작업 조회
        - `ai_eval_jobs`(또는 eval_jobs)에서 `eval_job_id`로 조회
        - 미존재 시 `404 NOT_FOUND` 반환
            - `code = EVAL_JOB_ID_NOT_FOUND`
    4. 권한 검증
        - 조회된 작업의 `application_id`로 `job_applications`를 조회하여 소유자 확인
        - 본인 지원서가 아니면 `403 FORBIDDEN` 반환
    5. 상태에 따라 응답 반환(200)
        - `status = PENDING` → `code = AI_JOB_PENDING`
        - `status = PROCESSING` → `code = AI_JOB_PROCESSING`
        - `status = SUCCEEDED` → `code = AI_JOB_SUCCEEDED`
        - `status = FAILED` → `code = AI_JOB_FAILED`
        - `status = CANCELED` → `code = AI_JOB_CANCELED`

### AI 작업 요청 취소 API

- **API 명세**
    - `DELETE /api/v1/applications/{eval_job_id}`
- **권한**
    - 로그인한 사용자
- **구현 상세**
    - **요청 (Headers)**
        - `Authorization: Bearer {accessToken}`
            - 누락/만료/검증 실패 시 `401 UNAUTHORIZED` 반환
    - **요청 (Path Param)**
        - `eval_job_id`(필수): 취소할 AI 작업 ID
            - 숫자(BIGINT) 형식 아니면 `400 BAD_REQUEST` 반환
- **처리 로직**
    1. 인증 토큰 검증 및 사용자 식별
        - AccessToken 검증 실패 시 `401 UNAUTHORIZED` 반환
    2. Path Param 유효성 검증
        - `eval_job_id` BIGINT 형식 오류 시 `400 BAD_REQUEST` 반환
    3. AI 작업 조회
        - `eval_job_id`로 작업 조회
        - 미존재 시 `404 NOT_FOUND` 반환
    4. 권한 검증
        - 해당 작업의 `application_id`가 본인 지원서인지 확인
        - 아니면 `403 FORBIDDEN` 반환
    5. 취소 가능 상태 전이 검증
        - 이미 `SUCCEEDED/FAILED/CANCELED`면 취소 불가
            - 정책 A: `409 CONFLICT`
    6. AI 팀 취소 호출
        - AI 팀에 “작업 취소” 요청
    7. DB 업데이트
        - 작업 상태 `CANCELED`로 변경, `updated_at` 갱신
        - 실패 시 `500 INTERNAL_SERVER_ERROR` 반환
    8. 응답 반환
        - 성공 시 `204 No Content`
- **응답**
    - `204 No Content` (body 없음)

### AI 종합 평가 결과 조회 API

- **API 명세**
    - `GET /api/v1/applications/{application_id}/evaluation`
- **권한**
    - 로그인한 사용자
- **구현 상세**
    - **요청 (Headers)**
        - `Authorization: Bearer {accessToken}`
            - 누락/만료/검증 실패 시 `401 UNAUTHORIZED` 반환
    - **요청 (Path Param)**
        - `application_id`(필수): 지원서 ID
            - 숫자(BIGINT) 형식 아니면 `400 BAD_REQUEST` 반환
- **처리 로직**
    1. 인증 토큰 검증 및 사용자 식별
        - AccessToken 검증 실패 시 `401 UNAUTHORIZED` 반환
    2. Path Param 유효성 검증
        - `application_id` BIGINT 형식 오류 시 `400 BAD_REQUEST` 반환
    3. 지원서(application) 존재 및 권한 검증
        - `job_applications`에서 `application_id` 조회 미존재면 `404`
        - `user_id != me`면 `403 FORBIDDEN` 반환
    4. 종합 평가 결과 조회
        - `ai_applicant_evaluation`에서 `job_application_id = application_id`로 조회
        - 미존재 시 `404 NOT_FOUND` 반환
    5. 결과 반환(200)