# [설계서] 기능별 멀티 에이전트 기반 AI 채용 분석 파이프라인

## 목차 (Table of Contents)

1. [1. 설계 개요 (Design Overview)](#1-설계-개요-design-overview)
    - [1.1 멀티 에이전트 시스템 도입 배경](#11-멀티-에이전트-시스템-도입-배경)
    - [1.2 설계 원칙](#12-설계-원칙)
    - [1.3 파이프라인 구성 전략](#13-파이프라인-구성-전략)
2. [2. [Pipeline 1] 공고 분석 멀티 에이전트 (ANN-02)](#2-pipeline-1-공고-분석-멀티-에이전트-ann-02)
    - [2.1 워크플로우 다이어그램](#21-워크플로우-다이어그램)
    - [2.2 에이전트 구성 및 역할](#22-에이전트-구성-및-역할)
    - [2.3 적용 기법](#23-적용-기법)
    - [2.4 구현 의사코드](#24-구현-의사코드)
3.  [3. [Pipeline 2] 서류 평가 및 점수 산출 멀티 에이전트 (COMM-06)](#3-pipeline-2-서류-평가-및-점수-산출-멀티-에이전트-comm-06)
    - [3.1 워크플로우 다이어그램](#31-워크플로우-다이어그램)
    - [3.2 에이전트 구성 및 역할](#32-에이전트-구성-및-역할)
    - [3.3 적용 기법](#33-적용-기법)
    - [3.4 구현 의사코드](#34-구현-의사코드)
4.  [4. [Pipeline 3] 맞춤형 피드백 제공 (RES-06)](#4-pipeline-3-맞춤형-피드백-제공-res-06)
    - [4.1 워크플로우 다이어그램](#41-워크플로우-다이어그램)
    - [4.2 에이전트 구성 및 역할](#42-에이전트-구성-및-역할)
    - [4.3 적용 기법](#43-적용-기법)
    - [4.4 구현 의사코드](#44-구현-의사코드)
5.  [5. [Pipeline 4] 지원자 간 서류 비교 멀티 에이전트 (CHAT-04)](#5-pipeline-4-지원자-간-서류-비교-멀티-에이전트-chat-04)
    - [5.1 워크플로우 다이어그램](#51-워크플로우-다이어그램)
    - [5.2 에이전트 구성 및 역할](#52-에이전트-구성-및-역할)
    - [5.3 적용 기법](#53-적용-기법)
    - [5.4 구현 의사코드](#54-구현-의사코드)
6.  [6. 기술 선정 및 타당성 (Technical Feasibility)](#6-기술-선정-및-타당성-technical-feasibility)
    - [6.1 LangGraph 선정 이유 (Why LangGraph?)](#61-langgraph-선정-이유-why-langgraph)
    - [6.2 기대 효과 (Expected Benefits)](#62-기대-효과-expected-benefits)

---

## 1. 설계 개요 (Design Overview)

### 1.1 멀티 에이전트 시스템 도입 배경
> **주제**: 단일 LLM 추론의 한계 극복과 점진적 품질 향상 (Iterative Refinement)

1.  **Long Context 처리의 한계 극복 (Lost in the Middle 방지)**
    *   포트폴리오나 자소서와 같이 호흡이 긴 문서를 단일 프롬프트로 한 번에 처리할 경우, LLM이 문맥의 중간에 위치한 세부 정보를 누락하거나 간과하는 'Lost in the Middle' 현상이 발생합니다.
    *   멀티 에이전트를 통해 문서를 섹션별로 분할 분석하거나, 특정 관점(직무 적합성, 문제 해결력 등)에 집중하여 처리함으로써 정보의 유실을 최소화합니다.

2.  **점진적 답변 보완 (Iterative Refinement)**
    *   복잡한 추론이 필요한 평가 업무는 한 번의 시도(Zero-shot)로 완벽한 결과를 얻기 어렵습니다.
    *   **생성(Generator) → 비평(Critic) → 수정(Refine)**의 루프 구조를 도입하여, 1차 분석 결과를 다른 에이전트가 검토하고 부족한 부분을 보완함으로써 답변의 깊이와 정확도를 단계적으로 고도화합니다.

[맨 위로](#목차-table-of-contents)

### 1.2 설계 원칙
> **주제**: 에이전트를 분리해야 하는 기술적/공학적 타당성

본 시스템은 LLM의 특성을 고려하여 다음과 같은 원칙하에 역할을 분리합니다.

1.  **어텐션 분산 방지 (Attention Optimization)**
    *   **이유**: LLM의 어텐션 메커니즘은 입력된 모든 토큰 간의 연관성을 계산합니다. 이때 원본 HTML 태그나 광고 같은 노이즈가 섞여 있으면 모델의 주의력이 분산되어 연산 정확도가 떨어집니다.
    *   **적용**: '노이즈 제거'와 '정보 구조화' 단계를 분리하여, 후속 에이전트가 고밀도 정보(High Density Data)에만 집중하도록 합니다.

2.  **연산 비용 최적화 (Cost Efficiency)**
    *   **이유**: 모든 작업에 고성능 모델을 사용하는 것은 비효율적입니다.
    *   **적용**: 단순 패턴 인식(추출)은 **경량 모델(Small LLM)**에, 복잡한 추론(평가)은 **고성능 모델(Large LLM)**에 배분하여 전체 파이프라인의 성능 대비 비용을 최적화합니다.

3.  **프롬프트 오염 방지 (Preventing Prompt Pollution)**
    *   **이유**: 하나의 프롬프트에 "추출하라", "요약하라", "평가하라" 등 이질적인 지시사항이 섞이면, 지시 간 간섭(Interference)으로 인해 모델이 혼란을 겪고 할루시네이션이 발생합니다.
    *   **적용**: 각 에이전트에게 단일 책임(Single Responsibility)만 부여하여 명확한 지시 이행을 보장합니다.

[맨 위로](#목차-table-of-contents)

### 1.3 파이프라인 구성 전략
> **주제**: 기능별 독립 에이전트 그룹화 및 상태(State) 관리 방식

전체 시스템은 비즈니스 목표에 따라 4개의 독립적인 **파이프라인(Pipeline)**으로 구분됩니다. 각 파이프라인은 `LangGraph`를 통해 **공유 상태(Shared State)**를 관리하며 순차적 또는 병렬적으로 에이전트를 오케스트레이션합니다.

*   **Pipeline 1 (공고 분석)**: 비정형 채용 공고를 분석하여 표준화된 직무 요구사항(JSON) 도출
*   **Pipeline 2 (서류 평가)**: 공고 기준에 맞춰 지원자의 역량을 정량·정성적으로 평가 (CoT 적용)
*   **Pipeline 3 (맞춤 피드백)**: 평가 결과에 기반하여 Critic-Coach 상호작용을 통한 서류 보완 가이드 제공
*   **Pipeline 4 (비교 분석)**: 다수 지원자 데이터를 매트릭스 형태로 대조하여 상대적 강점 리포트 생성

[맨 위로](#목차-table-of-contents)

---

## 2. [Pipeline 1] 공고 분석 멀티 에이전트 (ANN-02)
> **목표**: AI를 통해 채용 공고를 자동으로 분석하여 구조화하고, 지능형 중복 필터링을 통해 데이터베이스의 중복 적재를 방지

### 2.1 워크플로우 다이어그램
> **흐름**: [1차 DB 조회] → [2차 AI 분석 및 정규화] → [3차 벡터 유사도 기반 중복 검증]으로 이어지는 파이프라인

```mermaid
graph TD
    %% 1. 시작 및 초기 필터링 (Fast Track)
    Start(요청 시작) --> CheckURL{1차: DB 존재 확인}
    CheckURL -- "있음" --> ReturnOld[기존 결과 반환]
    
    CheckURL -- "없음" --> Scraping[에이전트: 공고 수집 및 구조화]
    Scraping --> GenFinger[중요 키워드 Fingerprint]
    GenFinger --> CheckFinger{중복 공고 확인}
    
    CheckFinger -- "일치 (중복)" --> ReturnOld
    CheckFinger -- "불일치 (신규)" --> ExtractItems["주요 키워드 추출 (기술스택 등)"]

    %% 2. 엔티티 정규화 (Normalization) - Hybrid (Logic + AI)
    subgraph "Normalization Process"
        ExtractItems --> CheckOrigin{Origin 매칭?}
        CheckOrigin -- "매칭 성공" --> ApplyStd[표준 용어 적용]
        
        CheckOrigin -- "실패" --> VectSearch[단어 단위 벡터 검색]
        VectSearch --> CheckSimWord{"유사도 확인"}
        
        CheckSimWord -- "높음 (>90%)" --> MapAlias[Alias 매핑]
        CheckSimWord -- "낮음 (<70%)" --> AddOrigin[신규 Origin 등록]
        
        CheckSimWord -- "애매함 (70~90%)" --> AI_Verify_Word[에이전트: 유의어 검증]
        AI_Verify_Word -- "동일 의미" --> MapAlias
        AI_Verify_Word -- "다른 의미" --> AddOrigin
        
        MapAlias --> ApplyStd
        AddOrigin --> ApplyStd
    end

    %% 3. 공고 중복 판별 (Deduplication) - Hybrid (Logic + AI)
    ApplyStd --> CalcDocVec[문서 전체 임베딩]
    CalcDocVec --> SearchMaster[Master DB 유사도 검색]
    SearchMaster --> CheckSim{"유사도 확인"}
    
    CheckSim -- "높음 (>95%)" --> LinkPost[기존 Master에 연결]
    CheckSim -- "낮음 (<70%)" --> NewMaster[신규 Master 생성]
    
    CheckSim -- "애매함 (70~95%)" --> AI_Verify_Doc[에이전트: 공고 동일성 검증]
    AI_Verify_Doc -- "동일 공고" --> LinkPost
    AI_Verify_Doc -- "다른 공고" --> NewMaster

    %% 4. 종료
    LinkPost --> SavePost[job_post 저장]
    NewMaster --> SavePost
    
    SavePost --> End([완료])
```
[맨 위로](#목차-table-of-contents)

### 2.2 에이전트 구성 및 역할
> **구성 원칙**: 기계적 처리가 가능한 영역은 시스템(Logic)에, 고차원 판단이 필요한 영역은 에이전트(AI)에 할당

#### 1. Scraping Agent (Collector)
*   **역할**: URL 기반으로 HTML을 수집하고, 노이즈를 제거하여 사전에 정의된 `JobPostingSchema`(JSON) 형태로 구조화합니다.
*   **특징**: 단순 텍스트 추출을 넘어, 필드별 데이터 타입(Type)을 준수하며 정보를 정제합니다.

#### 2. Word Verification Agent (Judge - Word)
*   **역할**: 벡터 검색 결과 유사도가 애매한(70~90%) 키워드에 대해, 이것이 '유의어(Alias)'인지 '완전히 새로운 단어(New Origin)'인지 맥락을 보고 판별합니다.
*   **예시**: "React"와 "React.js"는 유의어로, "Java"와 "JavaScript"는 다른 단어로 구분.

#### 3. Doc Verification Agent (Judge - Doc)
*   **역할**: 전체 문서 유사도가 애매한(70~95%) 공고에 대해, 이것이 '동일 공고(Duplicate)'인지 '다른 공고(New Master)'인지 최종 검증합니다.
*   **판단 기준**: 모집 인원 수, 마감 기한, 근무지 등 미세한 차이를 비교하여 동일성 여부를 결정합니다.
[맨 위로](#목차-table-of-contents)

### 2.3 적용 기법
*   **Schema-Force (Pydantic)**: 출력 형식을 엄격하게 제한하여 데이터 정합성 확보
*   **Hybrid Logic (Rule-Based + AI Judge)**: 명확한 구간은 알고리즘(Rule)으로 빠르게 처리하고, 모호한 구간(Threshold 70~90%)만 AI가 검증하는 이원화 전략으로 효율과 정확도 동시 달성
*   **Alias-Origin Mapping (Data Normalization)**: 기술 스택이나 회사명의 이명(Alias)을 표준 명칭(Origin)으로 매핑하여 데이터 품질 향상 (예: `ReactJS`, `리액트` → `React`)
*   **Content Fingerprinting**: 공고의 중요 텍스트(본문/키워드)에 대한 해시값을 생성하여, URL이 달라도 내용이 같으면 중복으로 판별 및 제거 (비용 절감)

### 2.4 구현 의사코드
> **주제**: 에이전트와 시스템 로직 간의 하이브리드 워크플로우 제어

```text
함수 공고_분석_파이프라인(URL):
    # 1. Fast Track
    만약 (URL이_존재하거나) 혹은 (내용_지문이_일치하면):
        저장된_기존_데이터_반환()
        종료

    # 2. 수집 및 구조화 (AI)
    원천_데이터 = 수집_에이전트.실행(URL)

    # 3. 데이터 정규화 (Hybrid)
    정규화된_데이터 = 정규화_로직_실행(
        데이터=원천_데이터,
        애매할_경우=검증_에이전트.단어_유의어_판단  # 70~90% 구간에서만 AI 호출
    )

    # 4. 중복 공고 판별 (Hybrid)
    중복_여부 = 중복_판별_로직_실행(
        데이터=정규화된_데이터,
        애매할_경우=검증_에이전트.문서_동일성_판단  # 70~95% 구간에서만 AI 호출
    )

    만약 (중복_여부 == 참):
        기존_마스터_공고에_연결()
    아니면:
        신규_마스터_공고_생성()
```
[맨 위로](#목차-table-of-contents)

---

## 3. [Pipeline 2] 서류 평가 및 점수 산출 멀티 에이전트 (COMM-06)
> **목표**: 공고별 평가 기준(Rubric)을 기반으로, 대규모 언어 모델(LLM)의 **Context Caching**과 **병렬 처리(Map-Reduce)** 기술을 활용하여 비용 효율적이고 정밀한 하이브리드 평가 시스템 구축

### 3.1 워크플로우 다이어그램
> **흐름**: [데이터 준비 및 캐싱] → [병렬 정밀 평가(Map)] → [종합 판단 및 리포트(Reduce)]의 3단계 고효율 파이프라인

```mermaid
graph TD
    Start((시작))
    
    %% 1. 데이터 준비 단계 (Data Preparation)
    subgraph "Data Preparation"
        direction TB
        %% 1-A. 공고 기준 로드
        Start --> LoadRubric["DB: 공고(job_master)의 평가 지표 로드<br/>(예: 기술역량, 직무경험, 기반지식, 태도)"]
        
        %% 1-B. 이력서 파싱 및 전처리
        Start --> CheckDB{1차: 서류 PDF 데이터 존재?}
        CheckDB -- "Yes (Cache)" --> LoadResume[기존 데이터 로드]
        CheckDB -- "No" --> PDF_Agent[Agent: PDF 파싱 및 텍스트 정제]
        PDF_Agent --> SaveResume["DB 저장 및 Context Caching 등록"]
        SaveResume --> LoadResume
    end
    
    %% 2. 준비 완료 후 Task 분배
    LoadRubric --> SplitTask["Task 분배 (공고 기준 + Cached Context ID)"]
    LoadResume --> CachedCtx[("Cached Context<br/>(서류 전체 문맥 유지)")]
    CachedCtx -.-> SplitTask
    
    %% 3. 병렬 평가 단계 (Map Phase)
    subgraph "Parallel Evaluation (Map Phase)"
        SplitTask --> Score_A["Agent: Scorer 1 (기술 역량)"]
        SplitTask --> Score_B["Agent: Scorer 2 (직무 경험)"]
        SplitTask --> Score_C["Agent: Scorer 3 (기반 지식)"]
        SplitTask --> Score_D["Agent: Scorer 4 (태도/협업)"]
    end
    
    %% 4. 결과 종합 및 리포트 생성 (Reduce Phase)
    Score_A --> Merge["Agent: Result Aggregator (종합 판단 및 리포트)"]
    Score_B --> Merge
    Score_C --> Merge
    Score_D --> Merge
    
    Merge --> End((분석 리포트 완성))
```
[맨 위로](#목차-table-of-contents)

### 3.2 에이전트 구성 및 역할
> **구성 원칙**: 데이터 준비(I/O), 정밀 분석(Analysis), 종합 판단(Synthesis)의 역할 분리

#### 1. PDF Parsing Agent (Agent 1)
*   **역할**: 복잡한 레이아웃의 PDF 이력서를 텍스트로 변환하고 **PII(개인정보) 마스킹** 등 전처리를 수행합니다.
*   **Output**: 정제된 텍스트 데이터를 반환합니다. (※ Context Caching 등록은 이후 워크플로우 시스템 레벨에서 수행)

#### 2. Parallel Scorer Agents (Agent 2 Group)
*   **역할**: 4가지 핵심 지표(기술 역량, 직무 경험, 기반 지식, 태도/협업)별로 특화된 **독립 채점관**들입니다.
*   **동작**: 공고(job_master)에서 불러온 자신의 담당 기준(Rubric)과 **Cached Context**를 참조하여 점수와 구체적인 근거(Reference)를 산출합니다.
*   **효과**: 각 에이전트가 오직 하나의 지표에만 집중하므로 **할루시네이션이 방지**되고 평가의 **깊이(Depth)**가 향상됩니다.

#### 3. Result Aggregator Agent (Agent 3)
*   **역할**: 각 Scorer가 산출한 미시적인 평가 결과들을 취합하여, 지원자의 강/약점을 종합적으로 분석합니다.
*   **출력**: 단순 합산 점수뿐만 아니라, 지원자에게 전달될 **톤앤매너가 조정된(Stylized) 최종 피드백 리포트**를 작성합니다.
*   **효과**: 개별 점수 간의 괴리(예: 기술 만점 vs 태도 0점)를 조정하여 **균형 잡힌 최종 판단**을 내립니다.

[맨 위로](#목차-table-of-contents)

### 3.3 적용 기법
*   **Context Caching (vs RAG)**: 이력서의 전체 문맥을 유지하기 위해 파편화된 검색(RAG) 대신 전체 텍스트를 캐싱하여, 문맥 연결성을 확보하고 반복 비용을 절감.
*   **Map-Reduce Parallelism**: 4가지 지표를 독립적으로 평가(Map)한 후 종합(Reduce)하여, 할루시네이션을 방지하고 정밀도를 극대화.
*   **DB-First Caching Strategy**: 값비싼 PDF 파싱 에이전트를 호출하기 전에 DB(또는 Cache)를 먼저 조회하여 불필요한 연산을 방지.

[맨 위로](#목차-table-of-contents)

### 3.4 구현 의사코드
> **주제**: Context Caching과 Map-Reduce 패턴을 적용한 하이브리드 평가 로직

```text
함수 서류_평가_파이프라인(공고_ID, 이력서_PDF):
    # 1. 데이터 준비 (DB-First & Caching)
    이력서_텍스트 = DB_조회(이력서_PDF)
    만약 (없으면):
        이력서_텍스트 = PDF_파싱_에이전트.실행(이력서_PDF)
        DB_저장(이력서_텍스트)
    
    # 토큰 비용 절감을 위해 캐시 등록
    캐시_ID = 컨텍스트_캐시_등록(이력서_텍스트)
    평가_지표들 = DB.공고_마스터_조회(공고_ID).지표_리스트

    # 2. Map Phase: 지표별 병렬 평가 (Parallel Scorer)
    평가_결과_리스트 = []
    병렬_실행_시작:
        반복 (지표 In 평가_지표들):
            # 이력서 원문 대신 '캐시_ID'만 전송 (속도/비용 최적화)
            결과 = 채점_에이전트.실행(타겟_지표=지표, 컨텍스트=캐시_ID)
            평가_결과_리스트.추가(결과)

    # 3. Reduce Phase: 종합 판단 (Aggregator)
    최종_리포트 = 종합_에이전트.실행(평가_결과_리스트)

    반환 최종_리포트
```

---

## 4. [Pipeline 3] 맞춤형 피드백 제공 (RES-06)
> **목표**: 포트폴리오를 다각도(논리/해결/기술)로 정밀 분석하고, **Critic-Refinement Loop**를 통해 고품질의 심층 컨설팅 리포트를 제공

### 4.1 워크플로우 다이어그램
> **흐름**: [데이터 캐싱] → [전문가 병렬 분석] → [통합 및 루프 검증(최대 3회)] → [최종 리포트]

```mermaid
graph TD
    Input["서류 데이터 (Context Caching 활용)"]
    
    %% Phase 1: 전문 분야 분석 (병렬)
    subgraph "Phase 1: Specialist Analysis"
        Input --> A1["Agent 1: ex: 논리 구조 평가관"]
        Input --> A2["Agent 2: ex: 해결 과정 평가관"]
        Input --> A3["Agent 3: ex: 기술 타당성 평가관"]
    end

    %% Phase 2: 종합 및 검증 (순환)
    subgraph "Phase 2: Synthesis & Refinement"
        A1 --> Editor["Agent 4: 통합 리포트 에디터"]
        A2 --> Editor
        A3 --> Editor
        
        Editor --> Critic{"Agent 5: 품질 검증관"}
        
        Critic -- "부적합 (피드백)" --> CheckRetry{재시도 횟수 < 3?}
        CheckRetry -- "Yes" --> Editor
        CheckRetry -- "No (강제 종료)" --> Output
    end

    Critic -- "승인 (Pass)" --> Output[최종 AI 분석 리포트]
```

### 4.2 에이전트 구성 및 역할
> **구성 원칙**: 전문가(Specialist)의 깊이 있는 분석과 비평가(Critic)의 엄격한 검증을 통한 품질 확보

#### 1. Domain-Specific Analysts (A1~A3)
*   **역할**: 논리 구조, 문제 해결력, 기술 타당성 등 **각자 부여받은 특정 평가 요소에만 집중**하여 깊이 있는 분석을 수행합니다.
*   **동작**: **Cached ID**를 참조하여 대용량 포트폴리오를 빠르게 로드하고, 자신의 전문 분야에 대한 상세 분석 리포트를 생성합니다.

#### 2. Report Editor (Synthesis Agent - A4)
*   **역할**: 3명의 전문가 의견을 종합하여 일관된 톤앤매너의 **통합 리포트(Executive Summary)**와 **상세 분석(Detail)**을 작성하고, Critic 요청 시 수정본을 생성합니다.

#### 3. Quality Critic (Refinement Agent - A5)
*   **역할**: 생성된 리포트가 사용자에게 실질적인 도움이 되는지 검증하고, 기준 미달 시 구체적인 보완 지침을 내려 **재작성을 지시(Loop)**합니다. (Max 3회)

### 4.3 적용 기법
*   **Context Caching**: 대용량 포트폴리오의 전체 문맥을 유지하면서도 반복적인 전문가 호출 비용을 최소화하기 위한 필수 기법.
*   **Ensemble Analysis**: 서로 다른 관점을 가진 여러 에이전트의 결과를 종합하여 편향을 줄이고 분석의 깊이를 더함.
*   **Critic-Refinement Loop**: '작성-검토-수정'의 인간적 작업 방식을 모방하여 결과물의 완성도를 점진적으로 향상.
*   **Mechanism Design (Retry Limit)**: 무한 루프에 빠지지 않도록 재시도 횟수를 시스템적으로 제한하여 비용 통제.
*   **Structured Summary (Context Optimization)**: 전문가 에이전트들의 방대한 분석 결과를 구조화된 요약본으로 변환하여 통합 에디터의 **컨텍스트 윈도우 한계**를 극복.
*   **Arbitration Logic (Conflict Resolution)**: 전문가들 간의 의견(예: 논리는 좋으나 기술이 부족)이 충돌할 경우, 통합 에디터가 이를 **중재(Arbitration)**하여 일관된 결론을 도출.

### 4.4 구현 의사코드
> **주제**: Context Caching 기반의 병렬 분석 및 Critic 수정 루프

```text
함수 맞춤_피드백_파이프라인(포트폴리오_PDF):
    # 0. 시스템: 데이터 준비 및 캐싱 (System Logic)
    텍스트_데이터 = PDF_파싱(포트폴리오_PDF)
    캐시_ID = 캐시_등록(텍스트_데이터)  # 비용 최적화

    # Phase 1: 전문가 병렬 분석 (Cache Reference)
    # 각 분석가는 대용량 텍스트 대신 '캐시_ID'만 참조하여 토큰 절약
    분석결과_목록 = 병렬_실행([
        분석가_에이전트.실행(분야='논리', 컨텍스트=캐시_ID),
        분석가_에이전트.실행(분야='해결', 컨텍스트=캐시_ID),
        분석가_에이전트.실행(분야='기술', 컨텍스트=캐시_ID)
    ])

    # Phase 2: 통합 및 루프 검증 (Synthesis & Refinement)
    현재_리포트 = 통합_에디터.초안_작성(분석결과_목록)
    반복_횟수 = 0

    While (반복_횟수 < 3):
        검증_결과 = 품질_검증관.평가(현재_리포트)
        
        만약 (검증_결과 == "승인"):
            반환 현재_리포트
            
        # 수정 요청 (Refinement Loop)
        현재_리포트 = 통합_에디터.수정(현재_리포트, 피드백=검증_결과.조언)
        반복_횟수 += 1

    반환 현재_리포트 # 3회 초과 시 최신 버전 반환
```


---

## 5. [Pipeline 4] 지원자 간 서류 비교 멀티 에이전트 (CHAT-04)
> **목표**: 두 지원자(1:1)의 우열을 가리기 위해 **Debate Architecture(토론 구조)**를 도입하여, 단순 나열식 비교보다 훨씬 깊이 있는 변별력과 통찰력을 제공

> **※ 왜 토론 구조인가? (SRP 준수)**
> 일반적인 비교 모델은 "A와 B를 읽고 비교하라"는 복합 과제를 수행하여 심층 분석에 실패하기 쉽습니다. 반면, 토론 구조는 **"A 옹호자"**와 **"B 옹호자"** 에이전트를 분리하여 각자 자신의 후보에게만 100% 집중(Single Responsibility)하게 합니다. 이를 통해 훨씬 날카롭고 구체적인 비교 근거를 도출할 수 있습니다.

### 5.1 워크플로우 다이어그램
> **흐름**: [A 옹호 발언] ↔ [B 옹호 발언] (토론) → [판정관의 최종 분석]

```mermaid
graph TD
    Input_A["지원자 A (Cached ID)"] --> Agent_A["Advocate A<br/>(A의 강점 방어)"]
    Input_B["지원자 B (Cached ID)"] --> Agent_B["Advocate B<br/>(B의 강점 방어)"]
    
    %% 토론 단계 (Max 3 Rounds)
    subgraph "Debate Phase (Max 3 Rounds)"
        Agent_A -- "주장/반박" --> Moderator{Judge Agent}
        Agent_B -- "주장/반박" --> Moderator
        
        Moderator -- "쟁점 정리 및 질의" --> CheckTurn{라운드 < 3?}
        CheckTurn -- "Yes" --> Agent_A
        CheckTurn -- "Yes" --> Agent_B
    end
    
    CheckTurn -- "No (토론 종료)" --> Output["최종 비교 리포트<br/>(승자 판정 및 상세 사유)"]
```

### 5.2 에이전트 구성 및 역할
> **구성 원칙**: 적대적(Adversarial) 구도를 형성하여 비교의 변별력 극대화

#### 1. Advocate Agents (A & B)
*   **역할**: 배정된 특정 지원자의 변호사 역할을 수행합니다. 상대 지원자의 약점을 파고들고, 자기 지원자의 강점을 부각하는 논리를 펼칩니다.
*   **특징**: 객관적 중립을 지킬 필요 없이, **철저히 편파적(Biased)**으로 행동하여 숨겨진 장점까지 찾아냅니다.

#### 2. Judge Agent (Moderator)
*   **역할**: 토론을 중재하고, **상대측 논리의 허점을 지적하는 '반박 주제'를 각 에이전트에게 전달**하여 심층적인 토론을 유도한 뒤, 최종 의사결정을 내립니다.
*   **출력**: "A는 기술적 깊이가 앞서고, B는 커뮤니케이션이 앞선다"는 식의 기계적인 중립이 아니라, **"현재 프로젝트의 긴급성을 고려할 때 A가 적합하다"**는 맥락적 결론을 내립니다.

### 5.3 적용 기법
*   **Moderated Debate Framework**: 에이전트 간 직접 대화가 아닌 **중재자(Judge)를 통한 간접 소통 방식**을 채택하여, 논점 이탈을 방지하고 비교의 공정성을 확보.
*   **Adversarial Prompting**: 에이전트끼리 경쟁하게 만들어 정보의 밀도를 높이는 프롬프트 엔지니어링 전략.
*   **Context Caching Strategy**: 반복적인 토론 턴(Turn)마다 발생하는 대용량 서류 로딩 비용을 절감하기 위해 캐시된 ID를 활용.

### 5.4 구현 의사코드
> **주제**: 라운드 제한(Max 3)이 있는 턴 방식 토론 제어

```text
함수 비교_분석_파이프라인(캐시_A, 캐시_B, 채용_상황):
    # 옹호자 생성 (ID만 전달)
    변호사_A = 에이전트_생성(역할="A 옹호", 컨텍스트=캐시_A)
    변호사_B = 에이전트_생성(역할="B 옹호", 컨텍스트=캐시_B)
    
    라운드 = 0
    현재_쟁점 = "A와 B 중 누가 더 적합한가?"

    While (라운드 < 3):
        # 쟁점에 대한 각 변호사의 발언 (근거 필수)
        발언_A = 변호사_A.반박(쟁점=현재_쟁점)
        발언_B = 변호사_B.반박(쟁점=현재_쟁점)

        # 판정관의 중간 분석
        판정_결과 = 판정관_에이전트.분석(발언_A, 발언_B, 컨텍스트=채용_상황)
        
        If (판정_결과.결론_도출_완료):
            Break
            
        현재_쟁점 = 판정_결과.다음_토론_주제 # 예: "A의 기술적 깊이에 대해 논하시오"
        라운드 += 1
    
    반환 판정_결과.최종_리포트
```

---

## 6. 기술 선정 및 타당성 (Technical Feasibility)
> **핵심 기술**: **LangGraph**를 활용한 Stateful Multi-Agent Orchestration

### 6.1 LangGraph 선정 이유 (Why LangGraph?)
본 프로젝트는 단순한 선형(Linear) 처리가 아니라, **순환(Context Loop)**과 **병렬(Parallelism)**, **조건부 분기(Conditional Branching)**가 복합적으로 얽힌 고도화된 워크플로우를 가집니다. 이를 효과적으로 구현하기 위해 **LangGraph**를 채택했습니다.

| 파이프라인 | 설계 특징 | LangGraph 활용 포인트 |
| :--- | :--- | :--- |
| **P1 공고 분석** | **Hybrid Branching** | `Conditional Edge`를 사용하여 신뢰도 점수에 따라 Rule-Based와 AI 에이전트 경로를 동적으로 분기 처리. |
| **P2 서류 평가** | **Map-Reduce** | 하나의 State를 여러 서브 노드(Scorers)로 분산(Fan-out)하고, 결과를 다시 하나로 모으는(Fan-in) 병렬 처리 구조 구현 용이. |
| **P3 맞춤 피드백** | **Critic Loop** | 품질 기준을 통과할 때까지 작성-검토 과정을 반복하는 **Cyclic Graph** 구조를 `State Management`를 통해 안정적으로 제어 (Infinite Loop 방지). |
| **P4 지원자 비교** | **Turn-based Debate** | 토론의 라운드(Round) 상태를 유지하며, 에이전트 간 발언권을 순차적으로 제어하고 종료 조건을 체크하는 **State Machine** 구현. |

### 6.2 기대 효과 (Expected Benefits)
1.  **복잡성 제어**: 스파게티 코드가 되기 쉬운 멀티 에이전트 로직을 **그래프(Node & Edge)** 형태로 직관적으로 시각화 및 관리 가능.
2.  **상태 지속성 (Persistence)**: 각 단계의 중간 결과(State)가 보존되므로, 에러 발생 시 처음부터 다시 하는 것이 아니라 해당 지점부터 **재시도(Retry)** 가능.
3.  **확장성**: 추후 '면접 시뮬레이션' 등 새로운 파이프라인 추가 시, 기존 그래프에 서브그래프(Subgraph) 형태로 손쉽게 연결 가능.

---