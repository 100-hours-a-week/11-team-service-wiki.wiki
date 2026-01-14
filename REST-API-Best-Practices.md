<blockquote>
<p>REST 원칙을 맹목적으로 따르기보다 팀의 협업 방식과 시스템 특성을 고려하여 일관성과 실용성을 우선한 API 설계 기준을 정의합니다.</p>
</blockquote>
<h2>REST API란?</h2>
<p>REST(Representational State Transfer)는 리소스를 중심으로 URI를 설계하고 HTTP Method를 통해 해당 리소스에 대한 행위를 정의하는 API 설계 스타일입니다.</p>
<ul>
<li>URI는 리소스를 식별하는 명사로 사용합니다.</li>
<li>행위는 HTTP Method를 통해 표현합니다.</li>
<li>상태가 아닌 리소스 중심으로 API를 설계합니다.</li>
<li>각 요청은 이전 요청에 의존하지 않는 무상태(Stateless)한 통신을 지향합니다.</li>
</ul>
<h2>REST API 적용 기준</h2>
<h3>URL 설계</h3>
<ul>
<li>URL은 <strong>명사</strong>를 사용하고 <strong>복수형</strong>을 작성합니다.</li>
<li>리소스 간 <strong>관계</strong>가 있을 경우에는 <strong>중첩된 경로</strong>를 사용해 계층 구조를 표현합니다.</li>
<li>URL에는 <strong>동사</strong>를 포함하지 않습니다**.**</li>
</ul>
<pre><code class="language-jsx">POST /users                         // 사용자 생성

GET /users/{userId}/alarm           // 사용자 알람 설정 정보 조회
</code></pre>
<h3><strong>HTTP Method 사용 원칙</strong></h3>
<p>HTTP Method는 <strong>리소스에 대한 행위를 명확히 표현하기 위한 수단</strong>으로 사용하며</p>
<p>각 Method의 의미에 맞게 <strong>일관되게 적용</strong>합니다.</p>

Method | 사용 기준
-- | --
GET | 리소스를 조회할 때 사용
POST | 리소스를 생성할 때 사용
PUT | 리소스 전체를 교체할 때 사용
PATCH | 리소스의 일부 속성만 수정할 때 사용
DELETE | 리소스를 삭제할 때 사용


<ul>
<li>GET 요청에는 Body를 포함하지 않습니다.</li>
<li>GET 요청은 서버 또는 DB 상태를 변경하지 않습니다.</li>
</ul>
<h3><strong>HTTP 상태 코드 사용 원칙</strong></h3>
<p>HTTP 상태 코드는 요청 처리 결과를 <strong>의미적으로 명확하게 전달하기 위한 수단</strong>으로 사용하며 성공 여부뿐 아니라 오류의 책임 주체를 구분하는 데 활용합니다.</p>
<p><strong>성공 응답</strong></p>
<ul>
<li><strong>200 OK</strong>: 요청이 정상적으로 처리된 경우</li>
<li><strong>201 Created</strong>: 리소스 생성이 성공적으로 완료된 경우</li>
<li><strong>202 Accepted: 요청은 정상적으로 접수되었으나 비동기 처리로 인해 아직 완료되지 않은 경우</li>
<li><strong>204 No Content</strong>: 요청은 성공했으나 응답 본문이 필요 없는 경우 (예: 삭제)</li>
</ul>
<p><strong>클라이언트 오류</strong></p>
<ul>
<li><strong>400 Bad Request</strong>: 요청 형식 오류, 필수 파라미터 누락 등</li>
<li><strong>401 Unauthorized</strong>: 인증 정보가 없거나 유효하지 않은 경우</li>
<li><strong>403 Forbidden</strong>: 인증은 되었으나 접근 권한이 없는 경우</li>
<li><strong>404 Not Found</strong>: 요청한 리소스가 존재하지 않는 경우</li>
<li><strong>422 Unprocessable Entity: 요청 형식은 올바르지만 비즈니스 로직 또는 의미적 검증에 실패한 경우</li>
</ul>
<p><strong>서버 오류</strong></p>
<ul>
<li><strong>500 Internal Server Error</strong>: 서버 내부 로직 처리 중 오류가 발생한 경우</li>
</ul>
<h3><strong>응답 형식 통일 원칙</strong></h3>
<p>모든 API는 <strong>일관된 JSON 응답 구조</strong>를 사용하여 클라이언트에서의 처리 로직을 단순화하고 에러 및 상태를 명확하게 전달하도록 합니다.</p>
<ul>
<li>Request/Response Body는 항상 동일한 JSON 구조를 유지합니다.</li>
<li>불필요한 중첩 구조는 지양합니다.</li>
<li>중첩된 객체가 필요한 경우, <strong>DTO를 명확히 분리</strong>하여 책임을 구분합니다.</li>
</ul>
<pre><code class="language-jsx">{
  &quot;status&quot;: 200,
  &quot;code&quot;: &quot;USER_FETCH_SUCCESS&quot;,
  &quot;message&quot;: &quot;사용자 정보를 성공적으로 불러왔습니다.&quot;,
  &quot;data&quot;: {
    &quot;id&quot;: 1,
    &quot;name&quot;: &quot;다영&quot;
  }
}
</code></pre>
<h3><strong>API 버전 관리 기준</strong></h3>
<p>API는 시간이 지남에 따라 기능이 추가되거나 응답 구조 및 동작 방식이 변경될 수 있습니다. 이때 기존 클라이언트와의 호환성(Backward Compatibility)을 유지하기 위해
명확한 버전 관리 기준을 적용합니다.</p>
<ul>
<li>헤더 또는 쿼리 파라미터 방식도 가능하지만 <strong>가독성과 명확성을 위해 URL 기반 버전 관리를 기본으로 사용합니다.</strong></li>
<li>API 버전은 <strong>URL 경로에 명시</strong>합니다.</li>
</ul>
<pre><code class="language-jsx">GET /api/v1/users           // 버전 1
GET /api/v2/users           // 버전 2
</code></pre>
<h3><strong>쿼리 파라미터 사용 원칙</strong></h3>
<p>쿼리 파라미터는 <strong>리소스를 조회할 때의 조건을 조정하는 용도</strong>로만 사용하며 필터링·정렬·페이지네이션을 표현하는 데 활용합니다.</p>
<ul>
<li>조건이 추가되거나 변경되더라도 <strong>API 경로(URL)는 변경하지 않습니다.</strong></li>
<li>쿼리 파라미터는 리소스의 표현 방식(조회 조건)을 조정하는 데 사용합니다.</li>
<li>여러 조건을 조합해도 하나의 조회 API로 유연하게 처리할 수 있도록 설계합니다.</li>
</ul>
<pre><code class="language-jsx">GET /posts?author=kim&amp;sort=createdAt&amp;page=2
</code></pre>
<h3><strong>보안 및 인증 적용 기준</strong></h3>
<p>REST API는 기본적으로 무상태(Stateless)하게 동작하므로 인증 및 인가 처리는 API 외부 상태에 의존하지 않도록 명확한 기준에 따라 구성합니다.</p>
<ul>
<li>모든 API 통신은 <strong>HTTPS</strong>를 기본으로 사용합니다.</li>
<li>인증은 <strong>JWT 기반 토큰 방식</strong>을 사용합니다.</li>
<li>Access Token과 Refresh Token을 분리해 관리합니다.</li>
<li>권한(Role) 기반 접근 제어(RBAC)를 적용합니다.</li>
</ul>
<pre><code class="language-jsx">POST /api/auth/login   → JWT 발급
GET /api/user/me       → Access Token으로 인증
POST /api/auth/token → Refresh Token으로 재발급
</code></pre>

## 참고
[Microsoft REST API Guidelines](https://github.com/microsoft/api-guidelines)

[JSON:APISpec](https://jsonapi.org/)
<!-- notionvc: 74571c57-b1e3-48d6-b8a2-a92f33cfb360 -->