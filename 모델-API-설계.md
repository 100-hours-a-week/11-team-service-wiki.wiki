
# 채용 매칭 AI API 문서

## 개요
채용 공고 분석, 지원자 역량 평가, 이력서/포트폴리오 분석을 제공하는 AI 기반 채용 서비스 API입니다.

---

## 📑 목차
1.  [API 엔드포인트 정의](#1-api-엔드포인트-및-공통-기능-정의)
2.  [API 공통 명세](#2-api-공통-명세)
3.  [API 상세 명세](#3-api-상세-명세)
    *   [3.1 채용 공고 분석 API](#31-채용-공고-분석-api)
    *   [3.2 지원자 평가 API](#32-지원자-평가-api)
    *   [3.3 지원자 비교 API](#33-지원자-비교-api)
    *   [3.4 이력서 분석 API](#34-이력서-분석-api)
    *   [3.5 포트폴리오 분석 API](#35-포트폴리오-분석-api)
    *   [3.6 저장된 공고 삭제 API](#36-저장된-공고-삭제-api)
4.  [서비스 아키텍처 연동 및 역할](#4-서비스-아키텍처-연동-및-역할)
5.  [HTTP 상태 코드](#5-http-상태-코드)
6.  [에러 응답 코드](#6-에러-응답-코드)

---

<a id="1-api-엔드포인트-및-공통-기능-정의"></a>
### 1. API 엔드포인트 및 공통 기능 정의

| **Method** | **Endpoint** | **기능 설명** |
| --- | --- | --- |
| **POST** | `/api/v1/job-posting/analyze` | 채용 공고 URL 분석 및 정보 추출 |
| **POST** | `/api/v1/applicant/evaluate` | 지원자 자소서/포트폴리오 직무 적합도 평가 |
| **POST** | `/api/v1/applicant/compare` | 지원자 간 경쟁력 비교 분석 |
| **POST** | `/api/v1/resume/analyze` | 이력서 AI 분석 및 피드백 제공 |
| **POST** | `/api/v1/portfolio/analyze` | 포트폴리오 AI 분석 및 피드백 제공 |
| **DELETE** | `/api/v1/job-posting/{job_posting_id}` | 분석 완료된 공고 데이터(메타+벡터) 삭제 |

---

<a id="2-api-공통-명세"></a>
### 2. API 공통 명세

#### 2.1 요청 구조 (Request Structure)
모든 API 요청은 **HTTP POST** 메서드를 사용하며, 요청 본문(Body)은 **JSON** 형식을 따릅니다.

#### 2.2 공통 요청 헤더 (Common Request Headers)
모든 API 호출 시 다음 헤더를 포함해야 합니다.

| 헤더 (Header) | 설명 | 필수 여부 | 비고 |
| :--- | :--- | :--- | :--- |
| `Content-Type` | `application/json` | O | 요청 데이터 형식 |

#### 2.3 공통 응답 구조 (Common Response Structure)
모든 API 응답은 성공 여부와 관계없이 아래와 같은 일관된 JSON 구조를 반환합니다.

| 필드 | 타입 | 설명 |
| :--- | :--- | :--- |
| `success` | `boolean` | 요청 처리 성공 여부 |
| `timestamp` | `string` | 응답 생성 일시 (ISO 8601) |
| `data` | `object` | 요청 처리 성공 시 반환되는 데이터 (실패 시 null) |
| `error` | `object` | 요청 처리 실패 시 반환되는 에러 정보 (성공 시 null) |

```json
{
  "success": true,
  "timestamp": "2026-01-05T10:30:00Z",
  "data": { /* API별 성공 데이터 */ },
  "error": null
}
```

#### 2.4 공통 에러 구조 (Common Error Structure)
요청 처리 중 오류가 발생한 경우 `success`는 `false`가 되며, `error` 필드에 상세 정보가 포함됩니다.

| 필드 | 타입 | 설명 |
| :--- | :--- | :--- |
| `error.code` | `string` | 에러 식별 코드 |
| `error.message` | `string` | 사용자용 에러 메시지 |
| `error.details` | `string` | 개발자 디버깅용 상세 정보 |

```json
{
  "success": false,
  "timestamp": "2026-01-05T10:30:00Z",
  "data": null,
  "error": {
    "code": "ERR_COMMON_INVALID_INPUT",
    "message": "입력값이 유효하지 않습니다.",
    "details": "필수 파라미터 [user_id]가 누락되었습니다."
  }
}
```

---

<a id="3-api-상세-명세"></a>
### 3.  API 상세 명세

<a id="31-채용-공고-분석-api"></a>
### 3.1 채용 공고 분석 API

POST /api/v1/job-posting/analyze

**Schema**

**Request**

| 필드 | 타입 | 필수 | 설명 |
| :--- | :--- | :--- | :--- |
| `url` | `string` | O | 분석할 채용 공고의 URL |


**Response**

| 필드 | 타입 | 설명 |
| :--- | :--- | :--- |
| `data.job_posting_id` | `number` | **채용 공고 ID** (DB 식별자) |
| `data.is_existing` | `boolean` | **기존 데이터 존재 여부** (중복 요청 시 true) |
| `data.company_name` | `string` | 회사명 |
| `data.job_title` | `string` | 공고 제목 (직무명) |
| `data.main_responsibilities` | `array` | 주요 업무 리스트 |
| `data.required_skills` | `array` | 필요 기술 스택 리스트 |
| `data.recruitment_status` | `string` | 채용 진행 상태 |
| `data.recruitment_period` | `object` | 채용 기간 (시작/종료일) |
| `data.ai_summary` | `string` | AI가 요약한 공고 핵심 내용 |
| `data.evaluation_criteria` | `array` | 직무평가 역량 리스트 |
| `data.evaluation_criteria[].name` | `string` | 직무역량 |
| `data.evaluation_criteria[].description ` | `string` | 직무역량 설명 |



> **💡 중복 공고 처리 (Duplicate Handling):**
> 입력된 URL이 이미 분석된 이력이 있는 경우, 크롤링 및 AI 분석 과정을 생략하고 **DB에 저장된 최신 데이터를 즉시 반환**합니다.
>
> 🔗 [관련 설계 이슈: 중복 공고 처리](https://github.com/orgs/100-hours-a-week/projects/289/views/2?pane=issue&itemId=148092772&issue=100-hours-a-week%7C11-team-service-wiki%7C33)


**요청/응답 예제**

cURL Request Example:
```bash
curl -X POST https://api.example.com/api/v1/job-posting/analyze \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://example.com/job-posting/kakeao-backend"
  }'
```

요청 (Request)

```json
{
  "url": "https://example.com/job-posting/kakeao-backend"
}
```

응답 (Response)

```json
{
  "success": true,
  "timestamp": "2026-01-05T10:30:00Z",
  "data": {
    "job_posting_id": 12345,
    "is_existing": true,
    "company_name": "테크컴퍼니",
    "job_title": "백엔드 개발자",
    "main_responsibilities": [
      "RESTful API 설계 및 개발",
      "데이터베이스 스키마 설계 및 최적화",
      "마이크로서비스 아키텍처 구축"
    ],
    "required_skills": [
      "Java/Spring Boot",
      "MySQL/PostgreSQL",
      "Docker/Kubernetes",
      "AWS"
    ],
    "recruitment_status": "진행중",
    "recruitment_period": {
      "start_date": "2026-01-01",
      "end_date": "2026-01-31"
    },
    "ai_summary": "클라우드 기반 마이크로서비스 아키텍처 경험을 가진 백엔드 개발자를 찾고 있으며, Java/Spring 생태계에 대한 깊은 이해가 필요합니다. DevOps 경험이 있다면 우대됩니다.",
    "evaluation_criteria": [
      {
        "name": "기술 적합성",
        "description": "spring 사용 경험을 통한 백엔드 개발 능력"
      },
      {
        "name": "학력 및 전공",
        "description": "전기, 전자, 제어 공학 전공의 학사 이상 학력"
      },
      {
        "name": "직무경험",
        "description": "spring백엔드 대규모 시스템 구현 경험"
      },
      {
        "name": "문제 해결 능력",
        "description": "제품 유효성 검증 및 신뢰성 테스트를 통한 문제 해결 능력"
      }
    ]
  },
  "error": null
}
```

---

<a id="32-지원자-평가-api"></a>
### 3.2 지원자 평가 API

POST /api/v1/applicant/evaluate

**Schema**

**Request**

| 필드 | 타입 | 필수 | 설명 |
| :--- | :--- | :--- | :--- |
| `user_id` | `string` | O | 평가할 사용자 ID |
| `job_posting_id` | `string` | O | 지원할 채용 공고 ID |


**Response**

| 필드 | 타입 | 설명 |
| :--- | :--- | :--- |
| `data.overall_score` | `number` | 종합 직무 적합도 점수 (0-100) |
| `data.competency_scores` | `array` | 세부 역량별 점수 리스트 |
| `data.competency_scores[].name` | `string` | 역량 항목명 |
| `data.competency_scores[].score` | `number` | 역량 점수 |
| `data.competency_scores[].description` | `string` | 역량 평가 상세 |
| `data.one_line_review` | `string` | AI 한 줄 평가 |
| `data.feedback_detail` | `string` | 상세 피드백 (강점 및 보완점 통합) |


**요청/응답 예제**

cURL Request Example:
```bash
curl -X POST https://api.example.com/api/v1/applicant/evaluate \
  -H "Content-Type: application/json" \
  -d '{
    "user_id": "test_user",
    "job_posting_id": 12345
  }'
```

요청 (Request)

```json
{
  "user_id" : "test_user", 
  "job_posting_id": 12345
}
```


응답 (Response)

```json
{
  "success": true,
  "timestamp": "2026-01-05T10:30:00Z",
  "data": {
    "overall_score": 78,
    "competency_scores": [
      {
        "name": "기술 스택 적합도",
        "score": 85,
        "description": "Spring Boot, Docker 등 요구 기술 충분히 보유"
      },
      {
        "name": "프로젝트 경험",
        "score": 80,
        "description": "마이크로서비스 아키텍처 구축 경험 우수"
      },
      {
        "name": "문제 해결 능력",
        "score": 72,
        "description": "트러블슈팅 사례 부족"
      },
      {
        "name": "커뮤니케이션",
        "score": 75,
        "description": "기술 문서화 및 협업 경험 양호"
      }
    ],
    "one_line_review": "기술 경험은 충분하나 현장 트러블슈팅 경험이 부족함",
    "feedback_detail": "최신 기술 스택에 대한 이해도가 높고 실제 서비스 운영 경험을 보유하고 있다는 점이 강점입니다. 다만 대규모 트래픽 처리 경험과 성능 최적화 사례에 대한 보완이 필요해 보입니다."
  },
  "error": null
}
```

<a id="33-지원자-비교-api"></a>
### 3.3 지원자 비교 API

POST /api/v1/applicant/compare


**Schema**

**Request**

| 필드 | 타입 | 필수 | 설명 |
| :--- | :--- | :--- | :--- |
| `job_posting_id` | `string` | O | 비교 기준이 되는 채용 공고 ID |
| `user_id` | `string` | O | 본인(사용자) ID |
| `competitor` | `string` | O | 비교 대상(경쟁자) ID |


**Response**

| 필드 | 타입 | 설명 |
| :--- | :--- | :--- |
| `data.comparison_metrics` | `array` | 비교 지표 리스트 |
| `data.comparison_metrics[].name` | `string` | 비교 항목명 |
| `data.comparison_metrics[].my_score` | `number` | 본인 점수 |
| `data.comparison_metrics[].competitor_score` | `number` | 경쟁자 점수 |
| `data.strengths_report` | `string` | 경쟁 우위 요소 요약 |
| `data.weaknesses_report` | `string` | 보완 필요 요소 요약 |


**요청/응답 예제**

cURL Request Example:
```bash
curl -X POST https://api.example.com/api/v1/applicant/compare \
  -H "Content-Type: application/json" \
  -d '{
    "job_posting_id": 12345,
    "user_id": "test_user01",
    "competitor": "test_user_02"
  }'
```

요청 (Request)

```json
{
  "job_posting_id": 12345,
  "user_id": "test_user01",
  "competitor": "test_user_02"
}
```

응답 (Response)

```json
{
  "success": true,
  "timestamp": "2026-01-05T10:30:00Z",
  "data": {
    "comparison_metrics": [
      {
        "name": "기술 스택 숙련도",
        "my_score": 85,
        "competitor_score": 78
      },
      {
        "name": "프로젝트 복잡도",
        "my_score": 72,
        "competitor_score": 80
      },
      {
        "name": "업무 경력 기간",
        "my_score": 90,
        "competitor_score": 75
      },
      {
        "name": "오픈소스 기여도",
        "my_score": 65,
        "competitor_score": 70
      },
      {
        "name": "문서화 능력",
        "my_score": 88,
        "competitor_score": 72
      }
    ],
    "strengths_report": "선택하신 지원자보다 백엔드 개발 경력이 더 길고, 기술 문서 작성 능력이 상대적으로 뛰어납니다.",
    "weaknesses_report": "상대 지원자 대비 대규모 프로젝트 경험이 부족하며, 오픈소스 커뮤니티 기여도가 낮습니다."
  },
  "error": null
}
```

---

<a id="34-이력서-분석-api"></a>
### 3.4 이력서 분석 API

POST /api/v1/resume/analyze

**Schema**

**Request**

| 필드 | 타입 | 필수 | 설명 |
| :--- | :--- | :--- | :--- |
| `user_id` | `string` | O | 분석할 사용자 ID |
| `job_posting_id` | `string` | O | 관련 채용 공고 ID |


**Response**

| 필드 | 타입 | 설명 |
| :--- | :--- | :--- |
| `data.ai_analysis_report` | `string` | AI 이력서 종합 분석 결과 |
| `data.job_fit_score` | `string` | 직무 적합도 평가 |
| `data.experience_clarity_score` | `string` | 경력 및 성과 명확성 평가 |
| `data.readability_score` | `string` | 이력서 가독성 및 신뢰도 평가 |

**요청/응답 예제**

cURL Request Example:
```bash
curl -X POST https://api.example.com/api/v1/resume/analyze \
  -H "Content-Type: application/json" \
  -d '{
    "user_id": "test_user",
    "job_posting_id": 12345
  }'
```

요청 (Request)

```json
{
  "user_id" : "test_user", 
  "job_posting_id": 12345
}
```

응답 (Response)

```json
{
  "success": true,
  "timestamp": "2026-01-05T10:30:00Z",
  "data": {
    "ai_analysis_report": "경력과 기술 스택이 체계적으로 정리되어 있어 직무 적합도가 높으나, 성과를 구체적인 수치로 표현하면 더욱 설득력이 있을 것입니다.",
    "job_fit_score": "직무 요구사항의 대부분을 충족하며, 핵심 기술 스택을 보유하고 있어 적합도가 매우 높습니다.",
    "experience_clarity_score": "업무 내용은 명확하나 구체적인 성과 수치가 부족하여 기여도를 파악하기 다소 어렵습니다.",
    "readability_score": "전반적으로 가독성이 우수하며 구조가 명확하여 정보를 파악하기 쉽습니다."
  },
  "error": null
}
```

---

<a id="35-포트폴리오-분석-api"></a>
### 3.5 포트폴리오 분석 API

POST /api/v1/portfolio/analyze

**Schema**

**Request**

| 필드 | 타입 | 필수 | 설명 |
| :--- | :--- | :--- | :--- |
| `user_id` | `string` | O | 분석할 사용자 ID |
| `job_posting_id` | `string` | O | 관련 채용 공고 ID |


**Response**

| 필드 | 타입 | 설명 |
| :--- | :--- | :--- |
| `data.ai_analysis_report` | `string` | AI 포트폴리오 종합 분석 결과 |
| `data.problem_solving_score` | `string` | 문제 해결 능력 평가 |
| `data.contribution_clarity_score` | `string` | 기여도 및 역할 명확성 평가 |
| `data.technical_depth_score` | `string` | 기술 깊이 및 실무성 평가 |

**요청/응답 예제**

cURL Request Example:
```bash
curl -X POST https://api.example.com/api/v1/portfolio/analyze \
  -H "Content-Type: application/json" \
  -d '{
    "user_id": "test_user",
    "job_posting_id": 12345
  }'
```

요청 (Request)

```json
{
  "user_id" : "test_user", 
  "job_posting_id": 12345
}
```

응답 (Response)

```json
{
  "success": true,
  "timestamp": "2026-01-05T10:30:00Z",
  "data": {
    "ai_analysis_report": "실무 중심의 프로젝트 경험과 높은 기술 활용도가 돋보이지만, 팀 프로젝트에서의 개인 기여도를 명확히 기술할 필요가 있습니다.",
    "problem_solving_score": "복잡한 비즈니스 로직을 동시성 제어 및 캐싱 전략 등을 통해 효과적으로 해결한 점이 매우 인상적입니다.",
    "contribution_clarity_score": "팀 프로젝트 수행 시 본인이 담당한 모듈과 기술적 의사결정 과정을 구체적으로 명시하면 더욱 좋을 것입니다.",
    "technical_depth_score": "Spring Boot의 고급 기능부터 CI/CD 구축까지 핵심 기술에 대한 깊이 있는 이해와 실무 적용 능력이 우수합니다."
  },
  "error": null
}
```

---

<a id="36-저장된-공고-삭제-api"></a>
### 3.6 저장된 공고 삭제 API

분석 완료되어 저장된 채용 공고 데이터를 삭제합니다. 메타데이터(PostgreSQL)와 벡터 데이터(Weaviate)를 모두 정리합니다.

**DELETE** `/api/v1/job-posting/{job_posting_id}`

**Schema**

**Request**

*   **Path Parameter:**
    *   `job_posting_id` (number): 삭제할 공고의 고유 ID

**Response**

| 필드 | 타입 | 설명 |
| :--- | :--- | :--- |
| `success` | `boolean` | 삭제 성공 여부 |
| `data.deleted_id` | `number` | 삭제된 공고 ID |

> **⚠️ 주의:** 공고 삭제 시, 해당 공고와 연관된 **"지원자 평가 기록"이나 "이력서 분석 이력"이 있다면** 정책에 따라 같이 삭제되거나(Cascade), 삭제가 거부될 수 있음을 유의해야 합니다. (기본 정책: 공고 데이터만 삭제)

**요청/응답 예제**

cURL Request Example:
```bash
curl -X DELETE https://api.example.com/api/v1/job-posting/12345 \
  -H "Content-Type: application/json"
```

응답 (Response)

```json
{
  "success": true,
  "timestamp": "2026-01-05T10:30:00Z",
  "data": {
    "deleted_id": 12345
  },
  "error": null
}
```

---

<a id="4-서비스-아키텍처-연동-및-역할"></a>
### 4. 서비스 아키텍처 연동 및 역할

#### 4.1 전체 시스템 아키텍처 다이어그램
서비스는 클라이언트 요청을 메인 백엔드를 통해 AI 모델 API로 전달하며, AI 모델은 데이터베이스(PostgreSQL), 벡터 DB(Weaviate), 그리고 LLM 관측 도구(Langfuse)와 상호작용하여 결과를 생성합니다.

```mermaid

graph LR
    subgraph Public_Subnet [퍼블릭 서브넷]
        A[클라이언트] --> B[main backend]
    end

    subgraph Private_Subnet [프라이빗 서브넷]
        B --> C[API]
        C --> D[(Weaviate)]
        C --> E[(Postgres)]
        C --> F[Langfuse]
    end

```

#### 4.2 구성 요소별 역할 및 연동 흐름
**1. 메인 백엔드 (Main Backend)**
- 클라이언트(Web/App)와 AI 서비스 간의 게이트웨이 역할을 수행합니다.
- 사용자 인증 및 권한 검증 후 유효한 요청만 AI 모델 API로 전달합니다.

**2. AI 모델 API (Core Logic)**
- 채용 공고 분석, 자소서/포트폴리오 평가 등의 핵심 비즈니스 로직을 수행합니다.
- **Weaviate 연동**:
    - 이력서 및 채용 공고의 텍스트를 벡터화(Embedding)하여 저장합니다.
    - 유사한 합격 자소서 찾기, 공고 매칭 등을 위해 벡터 유사도 검색을 수행합니다.
- **PostgreSQL 연동**:
    - 분석 완료된 정량적 데이터(직무 적합도 점수, 추출된 키워드 등)를 구조화하여 저장합니다.
    - 사용자별 분석 이력 관리를 위한 메타데이터를 관리합니다.
- **Langfuse 연동**:
    - LLM 호출 시 사용되는 프롬프트의 버전을 관리하고 최적화합니다.
    - 토큰 사용량, 추론 시간, 품질 등을 모니터링하여 로그를 기록합니다.

---

<a id="5-http-상태-코드"></a>
### 5. HTTP 상태 코드

| HTTP 상태 코드 | 의미 | 발행 상황 예시 |
| :--- | :--- | :--- |
| **200 OK** | 요청 성공 | AI 분석이 정상적으로 완료되어 결과를 반환할 때 |
| **400 Bad Request** | 잘못된 요청 | 필수 필드 누락, 유효하지 않은 URL, 지원하지 않는 형식 등 |
| **404 Not Found** | 리소스 없음 | 요청한 공고나 사용자 ID가 존재하지 않을 때 |
| **500 Internal Server Error** | 서버 내부 오류 | 서버 로직 처리 중 예상치 못한 예외 발생 |
| **502 Bad Gateway** | 게이트웨이 오류 | AI 엔진 등 업스트림 서버로부터 잘못된 응답 수신 |
| **503 Service Unavailable** | 서비스 이용 불가 | 트래픽 폭주로 인한 과부하 또는 시스템 점검 중 |
| **504 Gateway Timeout** | 시간 초과 | AI 분석 작업이 제한 시간을 초과했을 때 |

<a id="6-에러-응답-코드"></a>
### 6. 에러 응답 코드

#### 6.1 공통 응답코드
| 응답 코드 | 메시지 | 설명 |
| :--- | :--- | :--- |
| `ERR_COMMON_INVALID_INPUT` | 입력값이 유효하지 않습니다. | 필수 파라미터 누락 또는 형식 오류 |
| `ERR_COMMON_NOT_FOUND` | 리소스를 찾을 수 없습니다. | 존재하지 않는 ID 또는 경로 요청 |
| `ERR_COMMON_SERVER_ERROR` | 서버 내부 오류가 발생했습니다. | 시스템 내부 로직 처리 중 에러 |

#### 6.2 API별 응답코드

**채용 공고 분석 API**
| 응답 코드 | 메시지 | 설명 |
| :--- | :--- | :--- |
| `ERR_JOB_ANALYSIS_FAIL` | 채용 공고 분석에 실패했습니다. | 크롤링 실패 또는 파싱 오류 (메시지로 상세 구분) |

**지원자 평가 API**
| 응답 코드 | 메시지 | 설명 |
| :--- | :--- | :--- |
| `ERR_EVAL_DATA_INSUFFICIENT` | 평가에 필요한 데이터가 부족합니다. | 자소서 또는 포트폴리오 내용 미흡 (메시지로 상세 구분)  |

**이력서/포트폴리오 분석 API**
| 응답 코드 | 메시지 | 설명 |
| :--- | :--- | :--- |
| `ERR_DOC_NOT_FOUND` | 등록된 문서(이력서/포트폴리오)가 없습니다. | 대상 리소스 미존재 (메시지로 상세 구분) |
| `ERR_DOC_READ_FAIL` | 문서를 읽는 중 오류가 발생했습니다. | 저장된 파일 손상 또는 읽기 권한 오류 |


