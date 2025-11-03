<html>
<body>
<!--StartFragment--><blockquote>
<p>이 문서는 프로젝트의 표준 구조와 각 레이어의 역할, 그리고 구현 규칙을 설명합니다.</p>
<p>신규 기능을 개발할 때 <strong>이 문서만 보고 그대로 따라 하면 일관된 DDD 구조로 코드를 작성할 수 있습니다.</strong></p>
</blockquote>


<h2>전체 구조 개요</h2>
<pre><code>com.example.project
 ├── presentation       // HTTP 요청/응답 담당
 │    ├── controller
 │    ├── converter      // request &lt;-&gt; command, result &lt;-&gt; response 변환
 │    └── dto
 │         ├── request
 │         └── response
 │
 ├── application        // 유스케이스 단위의 서비스 계층
 │    ├── usecase        // Command를 입력받아 Result를 반환
 │    ├── dto
 │    │    ├── command
 │    │    └── result
 │    └── mapper         // Command &lt;-&gt; Entity, Entity &lt;-&gt; Result 변환
 │
 ├── domain             // 비즈니스 핵심 규칙, 순수 로직
 │    ├── entity
 │    ├── service
 │    └── repository     // interface만 정의
 │
 ├── infra              // 구현 세부사항 (DB, 외부 API 등)
 │    └── repository     // Repository 구현체
</code></pre>

<h2>핵심 원칙</h2>
<ol>
<li>
<p><strong>의존성 방향은 단방향이어야 한다.</strong></p>
<pre><code>presentation → application → domain → infra
</code></pre>
<p>각 계층은 바로 아래 계층만 참조할 수 있습니다.</p>
</li>
<li>
<p><strong>도메인은 순수해야 한다.</strong></p>
<ul>
<li>Spring, JPA, Lombok 등의 어노테이션을 직접 붙이지 않는다.</li>
<li>외부 기술에 의존하지 않는다.</li>
</ul>
</li>
<li>
<p><strong>트랜잭션은 application(usecase) 계층에서 시작한다.</strong></p>
</li>
<li>
<p><strong>DTO는 절대 다른 계층으로 넘기지 않는다.</strong></p>
<ul>
<li>Request/Response DTO는 <code>presentation</code> 전용.</li>
<li>Command/Result는 <code>application</code> 전용.</li>
</ul>
</li>
<li>
<p><strong>데이터 변환은 Converter와 Mapper에서만 수행한다.</strong></p>
<ul>
<li>Controller 안에서는 절대 직접 변환하지 않는다.</li>
</ul>
</li>
</ol>

<h2>계층별 역할 &amp; 규칙</h2>
<h2>Presentation Layer</h2>
<blockquote>
<p>HTTP 요청과 응답을 처리하는 계층입니다.</p>
</blockquote>
<h3>구성</h3>
<pre><code>presentation
 ├── controller
 ├── converter
 └── dto
      ├── request
      └── response

</code></pre>
<h3>역할</h3>
<ul>
<li>외부 API 진입점 (Controller)</li>
<li>요청 DTO → Command 변환 (Converter)</li>
<li>Result → 응답 DTO 변환 (Converter)</li>
<li>인증 정보(SecurityUtils)에서 필요한 값 추출</li>
</ul>
<h3>작성 규칙</h3>
<ul>
<li>Controller는 <strong>비즈니스 로직 금지</strong>, 오직 흐름 제어만
<ul>
<li><strong>1 UseCase = 1 API endpoint</strong></li>
<li><strong>Controller는 API ‘그룹(도메인 단위)’으로 묶는다.</strong></li>
<li></li>
</ul>
</li>
<li>요청 DTO는 record 또는 불변 객체로 정의</li>
<li>응답 DTO는 Response 전용, <code>ApiResponse.ok()</code>로 감싸서 반환</li>
<li>Converter에 <code>toCommand()</code>, <code>toResponse()</code> 정의</li>
</ul>
<h3>예시</h3>
<pre><code class="language-java">@RestController
@RequestMapping(&quot;/users&quot;)
@RequiredArgsConstructor
public class UserController {
    private final CreateUserUseCase createUserUseCase;
    private final UpdateUserProfileUseCase updateUserProfileUseCase;
    private final DeleteUserUseCase deleteUserUseCase;
    private final FindUserUseCase findUserUseCase;
    private final UserConverter converter;

    @PostMapping
    public ApiResponse&lt;UserResponse&gt; create(@RequestBody CreateUserRequest req) {
        var result = createUserUseCase.execute(converter.toCommand(req));
        return BaseResponse.onSuccess(converter.toResponse(result));
    }

    @PutMapping(&quot;/{id}&quot;)
    public ApiResponse&lt;UserResponse&gt; update(@PathVariable Long id, @RequestBody UpdateUserRequest req) {
        var result = updateUserProfileUseCase.execute(converter.toCommand(id, req));
        return BaseResponse.onSuccess(converter.toResponse(result));
    }

    @GetMapping(&quot;/{id}&quot;)
    public ApiResponse&lt;UserResponse&gt; find(@PathVariable Long id) {
        var result = findUserUseCase.execute(new FindUserCommand(id));
        return BaseResponse.onSuccess(converter.toResponse(result));
    }

    @DeleteMapping(&quot;/{id}&quot;)
    public ApiResponse&lt;Void&gt; delete(@PathVariable Long id) {
        deleteUserUseCase.execute(new DeleteUserCommand(id));
        return BaseResponse.onSuccess(null);
    }
}

</code></pre>
<pre><code class="language-java">// presentation/dto/request/CreateUserRequest.java
public record CreateUserRequest(String name, String email) {}

// presentation/dto/response/UserResponse.java
public record UserResponse(Long id, String name, String email) {}

// presentation/converter/UserConverter.java
@Component
public class UserConverter {
    public CreateUserCommand toCommand(CreateUserRequest request, Long currentUserId) {
        return new CreateUserCommand(request.name(), request.email(), currentUserId);
    }
    public UserResponse toResponse(UserResult result) {
        return new UserResponse(result.id(), result.name(), result.email());
    }
}

</code></pre>

<h2>Application Layer</h2>
<blockquote>
<p>유스케이스 단위로 도메인 로직을 조합하고, 트랜잭션을 관리합니다.</p>
</blockquote>
<h3>구성</h3>
<pre><code>application
 ├── usecase
 ├── dto
 │    ├── command
 │    └── result
 └── mapper
</code></pre>
<pre><code class="language-java">application
 └── usecase
      ├── user
      │     ├── create
      │     │     ├── CreateUserUseCase.java // interface
      │     │     └── CreateUserService.java // 구현체
      │     ├── update
      │     │     ├── UpdateUserProfileUseCase.java
      │     │     └── UpdateUserProfileService.java
      │     │
      │     ├── signup                // 복합형 UseCase 패키지
      │     │     ├── SignUpUserUseCase.java
      │     │     └── SignUpUserService.java
      │     └── point
      │           ├── GrantWelcomePointUseCase.java
      │           └── GrantWelcomePointService.java
      │
      └── post
            ├── create
            │     ├── CreatePostUseCase.java
            │     └── CreatePostService.java
            └── delete
                  ├── DeletePostUseCase.java
                  └── DeletePostService.java

</code></pre>
<h3>역할</h3>
<ul>
<li>Command 입력을 받아 Result를 반환하는 <strong>유스케이스 중심 계층</strong></li>
<li>트랜잭션 관리</li>
<li>여러 도메인 서비스 조합</li>
<li>도메인 로직은 직접 구현하지 않음 (DomainService 호출)</li>
</ul>
<h3>작성 규칙</h3>
<ul>
<li><code>UseCase</code>는 하나의 시나리오(기능)에 대응</li>
<li><code>execute(Command)</code> 메서드만 노출</li>
<li>Command/Result는 record 또는 불변 객체로 설계</li>
<li><code>@Transactional</code>은 application 계층에서만 선언</li>
</ul>
<h3>UseCase 오케스트레이션과 트랜잭션 관리</h3>
<blockquote>
<p>대부분의 경우 UseCase 하나는 외부 API 한 개와 1:1로 대응하지만,</p>
<p>실제 서비스에서는 하나의 요청이 여러 비즈니스 시나리오를 포함하기도 합니다.</p>
<p>이때 <strong>UseCase를 조합(orchestrate)</strong> 하는 방식으로 복합 시나리오를 처리합니다.</p>
</blockquote>

기준 | 설명
-- | --
① 목적이 다르다 | 사용자의 의도가 다르면 다른 UseCase다.
예: 회원가입 vs 비밀번호 변경 |  
② 트랜잭션 경계가 다르다 | 커밋/롤백 단위가 다르면 분리
③ 입력과 출력이 다르다 | Command/Result가 완전히 다르면 분리
④ 시나리오가 독립적이다 | 하나의 기능이 독립적으로 호출될 수 있다면 UseCase 단위로 둔다



<h2>예제: 유저 등록 전체 흐름</h2>
<pre><code>Controller → Converter → UseCase → Domain → Repository → DB

</code></pre>
<ol>
<li><code>POST /users</code> 요청 → <code>CreateUserRequest</code></li>
<li>Converter가 <code>CreateUserCommand</code>로 변환</li>
<li><code>CreateUserUseCase.execute()</code> 실행</li>
<li>DomainService가 <code>User</code> 생성</li>
<li>Repository가 <code>UserEntity</code> 저장</li>
<li>결과를 <code>UserResult</code>로 변환</li>
<li>Converter가 <code>UserResponse</code>로 변환</li>
<li>Controller가 <code>ApiResponse.ok()</code>로 반환</li>
</ol>

<h2>이 구조의 핵심 이점</h2>
<ul>
<li><strong>트랜잭션 경계 명확</strong> → UseCase 단위로 관리</li>
<li><strong>순수한 도메인 로직 유지</strong> → 테스트 용이</li>
<li><strong>표준화된 데이터 흐름</strong> → 유지보수 쉬움</li>
<li><strong>계층 간 의존 단방향</strong> → 사이드이펙트 최소화</li>
<li><strong>기능별 유스케이스 분리</strong> → 확장성 향상</li>
</ul>

<h2>요약</h2>
<ul>
<li>DTO는 presentation, Command/Result는 application</li>
<li>Controller는 비즈니스 로직 금지</li>
<li>UseCase는 <code>execute(Command)</code>만 제공</li>
<li>트랜잭션은 Application 계층에서만</li>
<li>Domain은 순수하게</li>
<li>Repository 구현은 Infra로 분리</li>
<li>변환은 Converter/Mapper에서만</li>
</ul>

<!-- notionvc: 6c4fb618-e518-4301-b699-134ec179835f --><!--EndFragment-->
</body>
</html>