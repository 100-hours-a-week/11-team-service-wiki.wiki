# 프로젝트 이름 Backend Wiki

### [서비스 바로가기](여기에_서비스_URL_삽입)
[Backend Repository](여기에_백엔드_레포_URL_삽입)

<br />

## 목차
> - [개발 일정](#개발-일정)
> - [컨벤션 룰](#컨벤션-룰)
> - [트러블 슈팅](#트러블-슈팅)
> - [ERD](#ERD)
> - [API](#API)
> - [배포 환경 및 CI/CD 파이프라인](#배포-환경-및-CI/CD-파이프라인)
> - [코드 품질 관리 도구](#코드-품질-관리-도구)

<br />

## 개발 일정
| 기간 | 주요 작업 |
|------|-------------|
| MM/DD ~ | 작업 내용 작성 |

<br />

## 컨벤션 룰
<h3>1. 코드 스타일 가이드</h3>
<ol>
<li>EditorConfig 설정</li>
</ol>

설정 항목 | 값 | 설명
-- | -- | --
charset | utf-8 | 한글 및 특수문자 사용이 잦아 문자 인코딩 이슈를 방지하기 위함
end_of_line | lf | macOS·Linux 환경 기준으로 개발하여 개행 차이로 인한 diff를 줄이기 위함
indent_style | space | 탭 혼용으로 인한 가독성 저하를 방지하고 일관된 들여쓰기를 유지하기 위함
insert_final_newline | true | 파일 끝 개행을 유지하여 diff 안정성과 POSIX 표준을 맞추기 위함
trim_trailing_whitespace | true | 의미 없는 공백으로 인한 불필요한 변경 사항을 제거하기 위함
max_line_length | 120 | 코드 리뷰 시 가독성을 유지하면서도 과도한 줄바꿈을 방지하기 위한 기준


<hr>
<h3>2. CheckStyle 설정</h3>

항목 | 규칙
-- | --
클래스명 | PascalCase 사용 (예: ChatRoomService) — 클래스 역할이 명확히 드러나도록 하기 위함
변수명 및 메서드명 | camelCase 사용 (예: jobMasterId, createChatRoom) — Java 관례를 따르고 코드 흐름을 자연스럽게 읽기 위함
상수명 | UPPER_SNAKE_CASE 사용 (예: MAX_PARTICIPANTS) — 상수임을 한눈에 구분하기 위함
패키지명 | lowercase 사용, 도메인 기준 계층 구조 유지 — URL/파일 시스템 호환성과 도메인 책임 분리를 명확히 하기 위함
탭 사용 | 탭 사용 금지, space 4칸 사용 — IDE 설정 차이로 인한 들여쓰기 깨짐을 방지하기 위함
줄 바꿈 | 한 줄에 하나의 의미 있는 문장만 작성 — 디버깅 및 리뷰 시 변경 지점을 빠르게 파악하기 위함
최대 라인 길이 | 120자 초과 시 줄 바꿈 — 화면 분할 환경에서도 코드 가독성을 유지하기 위함
제어문 블록 {} | 모든 제어문에 중괄호 필수 사용 — 향후 로직 확장 시 실수로 인한 버그를 방지하기 위함
연산자 배치 | 연산자는 줄 끝에 위치하지 않음 — 조건식 가독성과 코드 해석의 명확성을 유지하기 위함
import 순서 | java → javax → org.springframework → 외부 → 내부 패키지 — 표준 라이브러리와 프로젝트 코드를 명확히 구분하기 위함
주석 스타일 | 클래스/공개 메서드는 Javadoc, 비즈니스 규칙은 라인 주석 — 역할 설명과 도메인 규칙을 구분해 기록하기 위함


<hr>
<h3>3. 커밋 메시지 컨벤션</h3>
<ul>
<li>
<ul>
<li>커밋 메시지는 type: message 형식을 따르며, 아래의 규칙을 따릅니다. **</li>
</ul>
</li>
</ul>
<p><strong>제목 규칙</strong></p>
<ul>
<li>
<p>제목은 다음 대소문자 스타일 중 하나를 따라야 합니다:</p>
<ul>
<li>sentence-case</li>
<li>start-case</li>
<li>pascal-case</li>
<li>upper-case</li>
<li>lower-case</li>
</ul>
</li>
<li>
<p>제목 끝에 마침표(.)를 사용하지 않습니다.</p>
</li>
<li>
<p>제목은 최소 5자 이상이어야 합니다.</p>
</li>
<li>
<p>전체 헤더는 72자를 초과하지 않아야 합니다.</p>
<p>→ 커밋 로그와 GitHub UI에서 한 줄로 읽히는 것을 기준으로 함</p>
</li>
</ul>

타입 | 설명
-- | --
build | 빌드 도구 및 의존성 설정 변경 — 실행 환경에 영향을 주는 변경
chore | 설정 변경, 잡무성 작업 — 기능과 무관한 유지보수 작업
content | ERD, 요구사항, API 명세 등 설계 문서 수정 — 코드 외 핵심 산출물 관리 목적
docs | README, Wiki 등 문서 수정 — 사용자 또는 팀원 안내용 문서 변경
feat | 새로운 기능 추가 — 사용자 관점에서 기능이 확장되는 경우
fix | 버그 수정 — 의도와 다른 동작을 바로잡는 경우
refactor | 기능 변경 없는 코드 구조 개선 — 가독성·유지보수성 향상 목적
style | 포맷, 공백, import 정렬 등 — 로직 변경 없이 스타일만 수정
test | 테스트 코드 추가 및 수정 — 기능 검증 범위 확장
deploy | 배포 관련 작업 — 배포 스크립트, 환경 설정 변경

### 커밋 메시지 형식

<pre><code>type: 제목 (#이슈번호)

본문 (선택 사항)

</code></pre>
<pre><code>feat: 기능 요약 (#이슈번호)

기능에 대한 간단한 설명 추가

</code></pre>

---

### 4. 추가 규칙

<ul> 
<li>PR 제목은 커밋 메시지와 동일한 형식을 유지하여 변경 목적을 한눈에 파악할 수 있도록 합니다.</li>
<li>한 번의 PR은 하나의 목적만 가지도록 하여 리뷰 범위를 명확히 합니다.</li>
<li>코드 리뷰를 거친 후 병합을 수행하여 품질과 팀 합의를 동시에 확보합니다.</li>
</ul>
<p>이 컨벤션을 준수하여 팀의 코드 품질을 유지하고 원활한 협업을 진행합시다!</p>
<br />

## 트러블 슈팅
- [1. 트러블 슈팅 제목](링크)

<br />

## ERD
> - [1단계 백엔드 테이블 정의서 및 설계 근거](1단계-백엔드-테이블-정의서-및-설계-근거)

[ERDCloud](https://www.erdcloud.com/d/DQsgxjW8o72fiTCWg)

## API
1. [API 인증 흐름](API 인증 흐름 링크)
2. [API 응답 규격](응답 규격 링크)
3. [에러 메세지 목록](에러 목록 링크)

[API 설계 Google sheets](https://docs.google.com/spreadsheets/d/1cYXi4W3n6atkYJTXWmD8vjIOH8jCiYJ8lJofMHkEyPA/edit?gid=1988172493#gid=1988172493)

[RESTAPI Best Practices](https://github.com/100-hours-a-week/11-team-service-wiki/wiki/REST-API-Best-Practices)

<br />

## 배포 환경 및 CI/CD 파이프라인
> 관련 구성 및 파이프라인 설명 작성

<br />

## 코드 품질 관리 도구
> 예시 <br>

| 도구 | 역할 | 목적 |
|------|-------------|-------------|
| .editorconfig |  |  |
| Checkstyle |  |  |
| JaCoCo |  |  |
| Java Test Fixtures |  |  |
| SonarQube |  |  |
