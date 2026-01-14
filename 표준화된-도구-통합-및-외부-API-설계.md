# 표준화된 도구 통합 및 외부 API 설계

## 1. 외부 시스템 및 도구 상호작용 시나리오
> **목적**: `멀티스텝-AI-파이프라인`(P1~P4) 실행을 위해 필수적인 외부 시스템 연동 지점을 식별하고, 각 호출의 목적과 데이터 흐름을 정의함.

### 1.1 외부 도구 및 시스템 연동 지점 (Interaction Points)

**A. 공통 필수 연동 (Common Layer)**
> 모든 파이프라인(P1~P4) 실행 시 기반이 되는 핵심 인프라 및 도구.

1.  **Model Serving (vLLM / External API)**
    *   **목적**: 모든 파이프라인의 **추론(Reasoning)** 및 텍스트 생성을 담당하는 코어 엔진.
    *   **I/O**: `Input(Standardized Prompt)` → `Output(JSON/Text Generation)`.
2.  **모니터링 및 관측성 (Observability)**
    *   **Grafana / Prometheus**: 시스템 리소스(CPU/GPU), API Latency, 에러율 등 **인프라 메트릭** 수집.
    *   **LangFuse**: LLM 애플리케이션 레벨의 **Trace(프롬프트 입출력, 토큰 사용량, 비용)** 추적 및 품질 평가.

**B. 파이프라인별 선택 연동 (Module Specific)**
> 각 파이프라인의 목적에 따라 선별적으로 사용되는 데이터 소스 및 도구.

1.  **[P1] 공고 분석 및 정규화**
    *   **Vector DB (Weaviate)**: 공고/스킬의 의미 기반 벡터 검색(유사도 측정) 및 엔티티 정규화.
    *   **Web Scraper**: URL 기반의 외부 채용 공고(Raw HTML) 수집.
    *   **RDB (PostgreSQL)**: 분석된 공고 마스터 데이터 및 정규화 엔티티 저장.
2.  **[P2] 서류 평가 (Resume Evaluation)**
    *   **File Storage (S3 / Local)**: 평가 대상인 이력서 원본 파일(PDF/Docx) 로드.
    *   **RDB (PostgreSQL)**: 평가 기준(Criteria) 로드 및 채점 결과 저장.
3.  **[P3/P4] 피드백 및 비교 분석**
    *   **RDB (PostgreSQL)**: 선행 파이프라인에서 처리된 구조화 데이터(이력서 파싱본, 평가 결과) 로드 (**Context Injection**).

---

## 2. 자체 모델 vs 상용 API 활용 분석 (Buy or Build)
> **전략**: 텍스트 분석(Reasoning)은 고성능 **상용 API(Buy)** 를, 임베딩 및 검색은 비용 효율적인 **모델(API) + 자체 DB(Build)** 방식을 혼합 적용함.

### 2.1 비교 분석 및 결정

| 구분 | 대상 작업 | 전략 | 선정 근거 (Cost/Perf/Sec) |
| :--- | :--- | :--- | :--- |
| **LLM (High Reasoning)** | P2(평가), P3(피드백), P4(비교) | **Buy (External API)**<br>*(e.g., GPT-4o)* | - **성능**: 복잡한 논리 추론과 한글 뉘앙스 파악에 최고 성능 필요.<br>- **비용**: 상대적으로 요청 빈도가 낮아 종량제가 합리적. |
| **LLM (Simple Task)** | P1(엔티티 추출), 단순 요약 | **Build (Internal)**<br>*(e.g., vLLM + Llama3)* | - **비용**: 공고 수집 등 대량 위상 반복 작업 시 로컬 구동이 비용 효율적.<br>- **보안**: 원천 데이터의 외부 유출 최소화. |
| **Embedding** | P1 정규화, 중복 감지 | **Buy (External API)**<br>*(e.g., text-embedding-3)* | - **성능**: 다국어(영어/한국어) 임베딩 품질 우수.<br>- **비용**: 토큰당 비용이 매우 저렴하여 자체 구축보다 경제적. |
| **Vector Search** | P1 유사도 검색 | **Build (Internal)**<br>*(e.g., Weaviate)* | - **보안**: 기업 내부 데이터(스킬셋 등) 자산화.<br>- **성능**: 네트워크 레이턴시 최소화 (Local Network). |

### 2.2 비용 최적화 및 보안 대책
*   **비용 최적화 (Caching)**:
    *   **Context Caching**: P2~P4에서 동일 공고(`job_masters`) 반복 참조 시 캐싱 적용 (LLM Input Token 절감).
    *   **Embedding Caching**: 동일 텍스트(예: "React")에 대한 벡터값을 Redis에 저장하여 API 호출 최소화.
*   **보안 대책 (PII Safety)**:
    *   이력서 파싱 단계(P2)에서 전화번호, 이메일 등 개인식별정보 정규식 마스킹 후 LLM 전송.

---

## 3. 안정성 및 장애 대응 전략 (Resilience)
> **목표**: 외부 API의 일시적 장애나 속도 제한(Rate Limit)이 전체 파이프라인의 중단으로 이어지지 않도록 함.

### 3.1 장애 대응 매커니즘 (Fallback Strategy)
1.  **재시도 정책 (Retry with Exponential Backoff)**
    *   대상: OpenAI API, Weaviate 접속.
    *   정책: 초기 대기 1초, 최대 5회 재시도, 지수 증가 (1s, 2s, 4s...).
2.  **서킷 브레이커 (Circuit Breaker)**
    *   조건: 최근 1분간 에러율 30% 초과 시 차단.
    *   동작: 즉시 실패 처리 후 **Dead Letter Queue(Kafka)** 로 메시지 이동, 운영자 알림 발송.

### 3.2 속도 제한 관리 (Rate Limiting)
*   **토큰 버킷 알고리즘 적용**: 외부 API 호출 전 `RateLimiter` 미들웨어 통과.
*   **할당량 관리**: 파이프라인(P1~P4)별 우선순위 부여 (P2 평가 프로세스 우선 할당).

---

## 4. 확장성 및 표준화 프로토콜 (Future Roadmap & MCP Strategy)

### 4.1 도구 통합 구조 설계 (Layered Architecture)

**A. 배경(직접적인 API 호출의 문제점) :**
비즈니스 로직(Service Layer)에서 `openai.create()`와 같은 벤더 SDK를 직접 호출할 경우 다음과 같은 문제가 발생한다.
1.  **벤더 종속성 심화**: 향후 비용 절감을 위해 모델을 변경(예: GPT-4 → Llama 3)하려면 수백 곳의 코드를 수정해야 한다.
2.  **테스트의 어려움**: 외부 API에 직접 의존하면 단위 테스트 시마다 과금이 발생하거나, 네트워크 상태에 따라 테스트가 실패한다.

**B. MCP 미도입 판단 (Decision on MCP)**
본 프로젝트에서 **MCP(Model Context Protocol)**를 도입하지 않는 이유는 다음과 같다.
*   **목적 불일치**: MCP는 LLM이 로컬/원격 자원(DB, 파일 시스템 등)을 **능동적으로 탐색(Browsing)**하고 권한을 위임받아 제어하기 위한 프로토콜이다.
*   **구조적 차이**: 반면, 본 프로젝트는 시스템(FastAPI)이 주체가 되어 LLM을 **정해진 목적(RPC)으로 단순히 호출**하는 구조이므로, MCP의 복잡한 연결 규약은 불필요한 오버헤드이다.

**C. 구현 전략 (Implementation Strategy)**
*   **Adapter Pattern 도입**: 통신 방식은 단순 REST/SDK를 사용하되, 벤더(OpenAI, vLLM)마다 상이한 인터페이스를 **내부 표준(Anti-Corruption Layer)**으로 통일하여 비즈니스 로직을 보호한다.

```mermaid
classDiagram
    %% 1. 추상화 계층 (Interface)
    class LLMProvider {
        <<Interface>>
        +generate(prompt: str, schema: BaseModel) JSON
    }

    %% 2. 구현체 계층 (Adapters)
    class OpenAIAdapter {
        +generate()
        -convert_to_openai_schema()
    }
    
    class vLLMAdapter {
        +generate()
        -build_vllm_payload()
    }

    %% 상속 관계
    LLMProvider <|.. OpenAIAdapter : Implements
    LLMProvider <|.. vLLMAdapter : Implements

    %% 3. 클라이언트 (Service Layer)
    class PipelineService {
        -llm: LLMProvider
        +analyze_resume()
    }

    %% 의존성 관계
    PipelineService ..> LLMProvider : Uses (Dependency Injection)
```


### 4.2 표준 입출력 포맷 (LangChain Output Parser)
LLM의 비정형 텍스트 출력을 정형 데이터로 변환하기 위해 **LangChain**의 **`PydanticOutputParser`**를 도입한다.

*   **구현 방식**:
    1.  **Format Instruction 주입**: 파서가 생성한 "JSON 포맷 가이드"를 시스템 프롬프트에 자동으로 주입하여 LLM이 스키마를 준수하도록 유도한다.
    2.  **자동 파싱 및 검증**: LLM의 응답(Raw Text)을 `parser.parse()` 메서드로 처리하여, 실패 시 즉시 에러를 반환하거나 재시도(OutputFixingParser) 로직을 수행한다.
*   **표준화 효과**:
    *   **Request**: `PromptTemplate`을 사용하여 입력 변수와 지시사항을 템플릿화.
    *   **Response**: 문자열이 아닌 검증된 `Pydantic 객체(BaseModel)`를 반환받아 서비스 로직의 안정성 확보.

### 4.3 확장성 및 유지보수 계획
> **목표**: 향후 LLaMA 3 등 오픈소스 LLM 도입이나 새로운 분석 도구 추가 시 변경 범위를 국소화함.

*   **인터페이스 원칙 (Dependency Injection)**
    *   각 파이프라인(`PipelineService`)은 구체적인 구현체(`OpenAIClient`)가 아닌 인터페이스(`LLMProvider`)에 의존하도록 설계.
*   **설정 기반 도구 로딩 (Config Driven)**
    *   `config.yaml` 변경만으로 사용 모델(GPT-4o ↔ Claude 3.5) 스위칭 가능하도록 구현.
