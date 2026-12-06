# 📚 Illo-on (일로온) 백엔드 코드·Git 사실 기반 기술 레퍼런스

> **문서 목적**: 이력서 작성 및 기술 면접 대비를 위해 저장소의 실제 Java 소스 코드, 설정 파일(`application.properties`, `build.gradle`), `src/update0617.md`, 그리고 `git log` 이력에서 **직접 확인된 사실(클래스명, 메서드명, 설정 수치, 커밋 해시, 변경 사유)**만을 정리한 기준 문서입니다. 측정되지 않은 성능 수치나 구현되지 않은 기능은 포함하지 않습니다.

---

## 1. 외부 AI 호출 시 트랜잭션 분리 및 DB·외부 API N+1 해결 구조

### 1-1. JPA 전역 설정 (`src/main/resources/application.properties`)
- `spring.jpa.open-in-view=false`: OSIV(Open Session In View)를 비활성화하여 서비스 트랜잭션 종료 즉시 영속성 컨텍스트를 닫고 DB 커넥션을 풀(HikariCP)에 반납하도록 설정했습니다.
- `spring.jpa.properties.hibernate.default_batch_fetch_size=100`: 지연 로딩 컬렉션 조회 시 IN 절 배치 조회 기본 크기를 100으로 설정했습니다.

### 1-2. 외부 API 호출 구간의 트랜잭션 경계 분리 (Connection Pool Starvation 방어)

외부 AI 서버(`RestClient`, 타임아웃 최대 30초) 호출 중 DB 커넥션을 점유하여 커넥션 풀이 고갈되는 현상을 막기 위해, **오케스트레이션(Facade/ApplicationService) 계층에서는 `@Transactional`을 제거하고 순수 DB 읽기/쓰기 전담 빈으로 트랜잭션을 격리**했습니다.

| 도메인 흐름 | 무트랜잭션 조율 클래스·메서드 | 트랜잭션 격리 클래스·메서드 | 동작 순서 및 설계 포인트 |
| :--- | :--- | :--- | :--- |
| **이력서 AI 분석 및 저장** | `ResumeAnalysisApplicationService.analyzeAndSave(Long resumeId)` | 내부 static `@Service` 빈 `ResumeAnalysisApplicationService.AiResumeFeedbackSaveService.saveFeedback(Long resumeId, String jsonResult)` (`@Transactional`) | ① `resumeRepository.findById(resumeId)` 조회 → ② **트랜잭션 외부**에서 `aiResumeAnalysisService.analyzeResume(resumeText)` 비동기 병렬 호출 및 `objectMapper.writeValueAsString` 직렬화 → ③ 별도 빈으로 분리된 `saveService.saveFeedback` 호출 시점에만 짧은 쓰기 트랜잭션을 열어 `AiResumeFeedback` 저장 (같은 클래스 내부 메서드 호출 시 발생하는 Spring AOP Self-invocation 프록시 우회 문제를 static 내부 `@Service` 빈 분리로 해결) |
| **마이페이지 통합 조회** | `MyPageFacade.getMyPageData(Long userId, Pageable pageable)` (`@Component`) | `UserRepository.findByIdWithProfile(Long id)` (Spring Data JPA 기본 읽기 트랜잭션) | ① 단일 패치 조인 쿼리로 `Users` + `Profile` 조회 직후 커넥션 즉시 반납 → ② 메모리에서 `UserProfileDto.from(user)` 변환 → ③ **트랜잭션 외부**에서 `jobBffService.getScrapedJobs(userId, pageable)` 호출하여 스크랩 목록 및 외부 공고 캐시/API 결합 |
| **채용 공고 스크랩 토글** | `ScrapedJobService.toggleScrap(Long userId, String jobId)` | `ScrapedJobCommandService.deleteIfExists(Long userId, String jobId)` (`@Transactional`), `ScrapedJobCommandService.saveScrap(...)` (`@Transactional`) | ① `deleteIfExists`로 기존 스크랩 존재 시 삭제 후 즉시 트랜잭션 커밋·종료(`"SCRAP_DELETED"`) → ② 미존재 시 **트랜잭션 외부**에서 `jobBffService.getJobDetail(jobId)`로 외부 AI 서버 상세 조회 → ③ `saveScrap`으로 신규 트랜잭션을 획득하여 마감일·생성일 파싱 후 `ScrapedJob` 저장(`"SCRAP_CREATED"`) |

> **[면접 대비 코드 점검 메모]**
> - `ResumeAnalysisApplicationService.analyzeAndSave`는 `spring.jpa.open-in-view=false` 환경에서 `@Transactional` 없이 `resumeRepository.findById(resumeId)`를 호출한 직후 `buildResumeText(Resume)`에서 `@OneToMany`(기본 `FetchType.LAZY`) 연관 컬렉션(`workExperiences`, `educations`, `awards`, `languages`, `certifications`)에 접근합니다. 운영/고도화 관점에서는 조회 전용 서비스 메서드(`@Transactional(readOnly = true)`)로 텍스트 조합 단계까지 묶거나 Fetch Join을 적용해 `LazyInitializationException` 가능성을 차단하는 개선 포인트를 함께 언급할 수 있습니다.

### 1-3. N+1 문제 해결 패턴 (DB 쿼리 N+1 & 외부 네트워크 I/O N+1)

1. **DB `left join fetch` 단일 쿼리 (`UserRepository.findByIdWithProfile`)**
   - 쿼리: `@Query("select u from Users u left join fetch u.profile where u.id = :id") Optional<Users> findByIdWithProfile(@Param("id") Long id)`
   - 효과: 마이페이지 조회(`MyPageFacade.getMyPageData`) 시 `Users` 조회 후 `Profile`을 추가 조회하던 쿼리를 1회 조인 쿼리로 통합했습니다.
2. **DB 일괄 조회 후 메모리 `Set<String>` 매핑 (`JobBffService.getRecommendedJobs`)**
   - 구현: 추천 공고(`topK` = 그리드 5개 / 캐러셀 12개) 목록에 사용자의 스크랩 여부를 표시할 때, 공고마다 `existsByUserAndJobId`를 반복 실행하지 않고 `scrapJobRepository.findByUserOrderByCreatedAtDesc(user)`로 해당 유저의 스크랩 엔티티를 1회 일괄 조회한 뒤 `Set<String> scrapedJobIds`로 변환하여 `scrapedJobIds.contains(rawJob.id())`로 메모리에서 `O(1)` 판별합니다.
   - *(사실 구분)* 스크랩 여부 DB 조회의 N+1은 `Set` 매핑으로 제거되었으나, AI 추천 API(`POST /api/v1/recommendations/{user_id}/general?top_k={topK}`)가 `job_id` 목록만 반환하므로 각 추천 공고의 상세 정보는 `for` 루프 내에서 `GET /api/v1/jobs/{job_id}`로 개별 호출합니다.
3. **스크랩 목록 조회 시 외부 API 반복 호출 캐싱 (`JobBffService.getScrapedJobs` → `JobDetailCacheService.getJobDetailCached`)**
   - 배경: 단일 진실 공급원(Single Source of Truth) 원칙에 따라 `ScrapedJob` 테이블(`scrap_jobs`)에는 공고 본문을 복제 저장하지 않고 `jobId`(외부 공고 UUID 문자열), `deadline`, `jobCreatedAt`만 저장합니다.
   - 구현: `JobBffService.getScrapedJobs(Long userId, Pageable pageable)`에서 페이징된 `Page<ScrapedJob>`을 순회하며 상세 정보를 채울 때, 별도 `@Service` 빈인 `JobDetailCacheService.getJobDetailCached(String jobId)`(`@Cacheable(value = "jobDetail", key = "#jobId")`)를 호출합니다.
   - 효과: 동일 클래스 내부 호출(Self-invocation)로 인해 `@Cacheable` 프록시가 무시되는 문제를 방지하고, 캐시 적중 시 외부 AI 서버 호출 없이 메모리에서 즉시 DTO를 조립합니다. (외부 API 장애 시에는 `"정보를 불러올 수 없는 공고입니다."` 기본값 DTO로 폴백 반환)

### 1-4. `CacheConfig` Caffeine 로컬 캐시 4종 상세 설정

`CacheConfig.CacheType` Enum에 정의되어 `SimpleCacheManager` + `Caffeine.newBuilder().recordStats().expireAfterWrite(...).maximumSize(...)`로 등록된 캐시 명세입니다.

| Enum 상수 | 캐시 이름 (`cacheName`) | 실제 `@Cacheable` 적용 위치 및 키 | TTL (`expireAfterWrite`) | 최대 개수 (`maximumSize`) | 비고 |
| :--- | :--- | :--- | :---: | :---: | :--- |
| `JOB_SUMMARIES` | `jobSummaries` | `JobBffService.getJobSummaries()` / `key = "'main_top_30'"` | 10분 | 1개 | Top 30 리스트 단일 객체만 보관하여 메모리 낭비 차단 |
| `JOB_SEARCH` | `jobSearch` | 초기 지역 검색(`searchJobsByLocation`)용으로 도입 (`b5c237fc` 커밋) | 10분 | 100개 | 동적 검색 전환(`59cea1e7` 커밋) 이후 현재 코드에서는 `CacheConfig`에 정책만 유지됨 |
| `JOB_SEARCH_DYNAMIC` | `jobSearchDynamic` | `JobBffService.searchJobs(JobSearchCondition)` / `key = "#condition.toCacheKey()"` | 10분 | 500개 | 키워드·지역·직군·경력·학력·페이지·사이즈 조합 문자열 키 |
| `JOB_DETAIL` | `jobDetail` | `JobDetailCacheService.getJobDetailCached(String jobId)` / `key = "#jobId"` | 30분 | 1,000개 | 스크랩 목록 조회 시 개별 공고 상세 응답 캐싱 |

---

## 2. `git log` 2026-04-28 커밋(엔티티 축소 및 도메인 재설계) 분석

### 2-1. 시점별 엔티티·파일 개수 변화 (Git 커밋 기준)

1. **`4ae7ec8c018e79d3d171e70e1640d4e3d751cf7d` (`2026-03-15`, `feat: 초기 세팅 및 AuthService 회원가입/로그인 로직 구현`)**
   - `src/main/java/com/career/analytics/entity/` 패키지 내 Java 파일 **총 29개** 생성 (`@Entity` 27개 + `enum` 2개 [`Gender`, `Role`]).
2. **`147f805190d145b8ada894902dbbae90a3ad50e1` (`2026-04-15`, `login refresh token update`)**
   - `RefreshToken.java` 1개 추가로 패키지 내 Java 파일 총 30개 (`@Entity` 28개 + `enum` 2개).
3. **`97eb6041010acd68c9181ef39bdd1ad60ac118e7` (`2026-04-28`, `이력서 중간 게이트 역할 생성`) & `dd9fcc7d5eeb3a697ffc92ce1f16e8f14ccb5ee5` (`2026-04-28`, `이력서 수정 전`)**
   - `97eb6041` 커밋에서 **총 15개의 `@Entity` 파일 일괄 삭제** → 패키지 내 Java 파일 **15개(`@Entity` 13개 + `enum` 2개)**로 축소.
4. **후속 이력서 애그리거트 완성 및 AI 피드백 저장 추가 (`HEAD` 기준)**
   - `605b366a487786099e7ca8f1dde00f364878d53a` (`2026-05-04`, `이력서 중간게이트로 추가 및 일경험 부분 수정`): `Resume.java`(`@Entity`), `CareerLevel.java`(`enum`) 추가.
   - 이후 `EducationStatus.java`(`enum`) 및 `fa8843f29bad7234a3cd9103ae9dc9b697799d62` (`2026-06-25`, `프로필, 검색 기능 파일 업데이트 개선 및 보강`)에서 `AiResumeFeedback.java`(`@Entity`) 추가.
   - **현재(`HEAD`) 최종 구성**: **`@Entity` 15개** (`Users`, `Profile`, `SocialLogin`, `RefreshToken`, `Resume`, `WorkExperience`, `Education`, `Award`, `Certification`, `Language`, `Portfolio`, `CoverLetter`, `AiResumeFeedback`, `ScrapedJob`, `Company`) + **`enum` 4개** (`Role`, `Gender`, `CareerLevel`, `EducationStatus`) = 총 19개 파일 (QueryDSL `Q*.java` 생성 클래스 기준 15개 엔티티 일치).

### 2-2. 2026-04-28 커밋에서 제거된 15개 엔티티 및 재설계 근거

| 제거 도메인 그룹 | 삭제된 `@Entity` 클래스 (15개) | 함께 삭제·수정된 코드 근거 (`git diff`) | 아키텍처 재설계 사유 (코드·커밋 기반) |
| :--- | :--- | :--- | :--- |
| **채용 공고·기업 상세 (5개)** | `JobPosting`, `JobRequirement`, `JobPreference`, `CompanyBenefit`, `IdealCandidate` | `JobPostingRepository`, `ScrapedJobRepository` 삭제. `Company`에서 `jobPostings`·`companyBenefits`·`idealCandidates` 컬렉션 제거, `ScrapedJob`에서 `JobPosting` `@ManyToOne` FK(`job_posting_id`) 제거 후 외부 공고 ID(`String jobId`) 참조 방식으로 전환 | 채용 공고 크롤링·원본 적재·추천 연산 책임을 외부 AI 서버로 일원화하고, 백엔드는 공고 원본을 중복 저장하지 않는 **BFF(중계·캐싱) + `jobId` 참조(SSOT)** 모델로 전환 |
| **스킬 정규화 매핑 (2개)** | `Skill`, `UserSkill` | `SkillRepository`, `UserSkillRepository` 삭제, `Users.userSkills` 컬렉션 제거 | 다대다(`Users`–`UserSkill`–`Skill`) 마스터 테이블 관리 오버헤드를 제거하고, 이력서 항목들을 텍스트로 조합(`buildResumeText`)해 LLM/AI 분석 서버가 비정형 역량을 직접 평가하는 구조로 단순화 |
| **세분화된 경력·활동 (3개)** | `ProjectAchievement`, `Activity`, `CareerDescription` | `ProjectAchievementController` / `Service` / `Repository` / `RequestDto` / `ResponseDto` 전체 삭제. **동일 커밋에서 `WorkExperience`에 `TEXT description` 필드 추가** | 경력·프로젝트 성과·경력기술서·대외활동으로 과도하게 파편화된 테이블을 `WorkExperience.description` 및 `Award` 중심으로 통폐합하여 입력 폼과 CRUD 복잡도 절감 |
| **문항별 자소서·면접 질문 (2개)** | `CoverLetterItem`, `InterviewQuestion` | `CoverLetter`에서 `Company` FK, `title`, `status`, `overallFeedback`, `coverLetterItems`, `interviewQuestions` 제거 후 단일 `TEXT content` 필드로 축소 | 기업별·문항별 다중 테이블 구조를 걷어내고, 이력서(`Resume`)와 `1:1`로 매핑되는 통합 자기소개서 본문(`content`) 구조로 재설계 |
| **취업 선호·로그 (3개)** | `EmploymentPreference`, `UserJobPreference`, `AiUsageLog` | `AiUsageLogRepository` 삭제, `Users` 내 `@OneToOne` / `@OneToMany` 양방향 필드 제거 | 보훈/병역·희망직무 RDB 테이블 대신 사전 설문 완료 플래그(`Users.isSurveyCompleted`, `SurveyController`) 및 외부 AI 맞춤 추천 API 연동으로 대체 |

### 2-3. `Users` 직결 구조 → `Resume` 중간 애그리거트(게이트) 도입
- **변경 전 (`ed4926a0` 이전)**: `Education`, `WorkExperience`, `Certification`, `Language`, `Award`, `Portfolio`, `CoverLetter`가 모두 `Users`(`user_id`)에 직접 `1:N`으로 매달려 있어 사용자당 이력서를 여러 개(기업별 맞춤 이력서 등) 만들 수 없는 구조였습니다.
- **변경 후 (`97eb6041` → `605b366a`)**: 커밋 메시지(`이력서 중간 게이트 역할 생성`) 그대로 `Users`와 하위 스펙 엔티티 사이에 **`Resume` 엔티티(`resumes` 테이블, `CascadeType.ALL`, `orphanRemoval = true`)**를 중간 게이트(Aggregate Root)로 배치하여 `Users (1) ── (N) Resume (1) ── (N/1) 하위 이력서 항목` 계층 구조 및 REST 하위 자원 URI(`/api/resumes/{resumeId}/...`)로 일원화했습니다.

---

## 3. AI 서버 연동 타임아웃, 비동기 병렬 처리, 예외 및 에러 응답 구조

### 3-1. `RestClient` 및 비동기 스레드 풀 설정
- **`RestClientConfig.aiServerRestClient()`**
  - `SimpleClientHttpRequestFactory` 기반 `connectTimeout = 30000` (30초), `readTimeout = 30000` (30초) 설정.
  - Base URL: `https://port-0-illo-on-server-mp2oa3fkd20c6566.sel3.cloudtype.app` (말미 `/` 자동 제거 방어 로직 포함).
  - 인터셉터: `RestClientLoggingInterceptor`를 등록해 요청 HTTP Method·최종 URI와 응답 Status Code를 로깅.
- **`AppConfig.aiAnalysisExecutor()`**
  - `@Bean(name = "aiAnalysisExecutor")`로 등록된 `ThreadPoolTaskExecutor` (`corePoolSize = 10`, `maxPoolSize = 30`, `queueCapacity = 100`, `threadNamePrefix = "ai-async-"`).
  - 기본 `ForkJoinPool.commonPool()` 대신 전용 스레드 풀을 주입(`@Qualifier("aiAnalysisExecutor")`)하여 외부 AI 네트워크 대기 스레드가 서버 공용 풀을 잠식하지 않도록 격리.

### 3-2. 서비스별 외부 AI 호출 및 예외 변환 흐름

1. **`AiResumeAnalysisService.analyzeResume(String resumeText)`**
   - 사전 검증: `resumeText == null || resumeText.isBlank()`이면 즉시 `AiAnalysisRequestException("분석할 이력서 텍스트가 비어있습니다.")` 발생.
   - 병렬 호출:
     - `feedbackFuture`: `CompletableFuture.supplyAsync(() -> fetchFeedback(resumeText), aiAnalysisExecutor)` → `POST /resume/analyze/feedback`
     - `activitiesFuture`: `CompletableFuture.supplyAsync(() -> fetchRecommendedActivities(resumeText), aiAnalysisExecutor)` → `POST /resume/analyze/activities`
   - 결과 결합: `feedbackFuture.thenCombine(activitiesFuture, ...).join()`으로 두 응답 도착 후 `feedback.mergeRecommendedActivities(activities)` 수행.
   - 예외 처리:
     - 각 `RestClient` 호출의 `onStatus`에서 **`4xx`는 `AiAnalysisRequestException`**, **`5xx`는 `AiServerException`** 발생.
     - `join()` 단계의 `catch (Exception e)`에서 `Throwable cause = e.getCause()`로 `CompletionException` 래핑을 해제하여 `AiAnalysisRequestException` 및 `AiServerException`은 원본 그대로 재던지고, 타임아웃(`ResourceAccessException`) 등 기타 예외는 `new AiServerException("AI 분석 중 통신 실패 또는 결과 병합 과정에서 에러가 발생했습니다.", e)`로 변환.
     - 추가로 `ResumeAnalysisApplicationService`에서 결과 JSON 직렬화(`JsonProcessingException`) 실패 시에도 `AiServerException`으로 변환.
2. **`ChatbotService.sendToAiServer(Long userId, ChatRequestDto request)`**
   - `Users`의 `Profile.careerLevel`을 추출하여 `AiChatRequestDto`로 조립 후 `POST /chat` 호출.
   - `onStatus`에서 **`4xx` 및 `5xx` 모두 `AiServerException`**을 발생시키며, 네트워크/타임아웃 예외 또한 `catch` 블록에서 `AiServerException`으로 일관되게 캡슐화.

### 3-3. `GlobalExceptionHandler` 에러 응답 규격

- **표준 에러 DTO (`com.career.analytics.exception.ErrorResponse`)**:
  - 필드 구성: `LocalDateTime timestamp`, `int status`, `String error`, `String message`
- **주요 예외별 HTTP 상태 코드 매핑**:
  - `AiServerException` → **`502 Bad Gateway`** (`status: 502`, `error: "Bad Gateway (AI)"`, `message: ex.getMessage()`)
  - `AiAnalysisRequestException` → **`400 Bad Request`** (`status: 400`, `error: "Bad Request (AI)"`, `message: ex.getMessage()`)
  - `InvalidFileException` → **`400 Bad Request`** (`status: 400`, `error: "Invalid File"`, `message: ex.getMessage()`)
  - `MethodArgumentNotValidException` → **`400 Bad Request`** (`ValidationErrorResponse`: 기본 4개 필드에 필드별 오류 맵 `Map<String, String> errors` 추가)
  - `BadCredentialsException` / `UnauthorizedAccessException` / `OAuth2LoginFailedException` → **`401 Unauthorized`**
  - `*NotFoundException` (`User`, `Profile`, `Job`, `Education`, `WorkExperience`, `Award`, `Certification`, `Language`, `Portfolio`, `CoverLetter`) → **`404 Not Found`**
  - `DuplicateEmailException` → **`409 Conflict`**
  - `Exception` (미처리 예외 폴백) → **`500 Internal Server Error`** (`message: "서버 내부 오류가 발생했습니다."`)

---

## 4. 인증·보안 필터 및 S3 파일 처리 핵심 구현 명세

- **JWT & Refresh 쿠키 (`JwtTokenProvider`, `AuthController`, `AuthService`, `application.properties`)**
  - `jwt.expiration=86400000` (Access Token 24시간), `jwt.refresh-expiration=1209600000` (Refresh Token 서명 14일).
  - DB `RefreshToken.expiresAt`은 발급 시점 + 14일(`LocalDateTime.now().plusDays(14)`), 브라우저 `ResponseCookie("refreshToken")`는 `httpOnly=true`, `secure=true`, `path="/api/auth/refresh"`, `maxAge=604800`(7일)로 설정.
- **OAuth2 + PortOne v2 CI 기반 계정 통합 (`OAuth2SuccessHandler`, `AuthService`, `PortOneService`, `UserDetailsImpl`)**
  - `UserDetailsImpl`이 `UserDetails`와 `OAuth2User`를 동시 구현하여 일반/소셜 인증 주체를 단일화.
  - 소셜 로그인 성공 시 `OAuth2SuccessHandler`가 `boolean isNewUser = (user.getCi() == null)`로 본인인증 완료 여부를 판별하여 리다이렉트 쿼리 파라미터(`token`, `refreshToken`, `isNewUser`, `isSurveyCompleted`)로 전달.
  - 신규 소셜 유저가 본인인증 후 `POST /api/auth/oauth2/integrate` 호출 시 `PortOneService.getIdentityVerification(verificationId)`가 `GET https://api.portone.io/identity-verifications/{verificationId}`(`Authorization: PortOne {apiSecret}`)로 PortOne v2 API를 조회해 `ci`, `name`, `phoneNumber`를 확보하고, 동일 `ci`를 가진 기존 회원이 있으면 임시 소셜 유저의 `SocialLogin` 연동 정보를 기존 회원에게 이관(Merge) 후 임시 계정을 삭제하며, 없으면 임시 계정에 `ci`와 프로필 실명·전화번호를 업데이트해 정식 회원으로 승격.
- **요청 제어 및 보안 필터 (`RateLimitFilter`, `MaliciousBotTarpitFilter`, `SecurityConfig`)**
  - `RateLimitFilter` (`@Component`): Bucket4j `Bandwidth.classic(5, Refill.intervally(5, Duration.ofSeconds(1)))` 기반으로 `GET /api/jobs` 요청에 대해 클라이언트 IP(`X-Forwarded-For` 우선 추출)당 초당 최대 5회로 제한하며, 초과 시 `429 Too Many Requests` JSON 반환.
  - `MaliciousBotTarpitFilter`: `SecurityFilterChain`의 `CorsFilter` 앞단에 배치되어 취약점 스캔 봇 경로 접근을 지연·차단.
- **S3 업로드·조회 분리 (`S3UploadService`, `S3PresignedUrlService`)**
  - 업로드: `S3UploadService.uploadFiles`가 멀티파트 파일 확장자(`pdf`, `jpg`, `jpeg`, `png`, `gif`, `bmp`, 파일/요청 최대 `50MB`) 검증 후 `S3Template.upload`로 서버 경유 업로드(`resumes/{UUID}.{ext}`).
  - 조회: `ResumeService`(`getMyResumes`, `getResumeDetail`)에서 포트폴리오 URL 반환 시 `S3PresignedUrlService.extractKeyFromUrl`로 객체 키를 추출한 뒤 `S3Presigner.presignGetObject`로 유효기간 **30분**(`spring.cloud.aws.s3.presigned.expiration-minutes=30`)의 Presigned GET URL로 변환.

---

## 5. 전체 컨트롤러(`controller/`) API 엔드포인트 전수 조사표

`src/main/java/com/career/analytics/controller/` 내 19개 컨트롤러, 총 55개 엔드포인트 전수 조사 결과입니다. (미사용 `controller/ErrorResponse.java` 레코드 제외)

| # | 컨트롤러 클래스 | 클래스 `@RequestMapping` | HTTP Method | 최종 결합 URI | 핸들러 메서드명 | 인증 조건 (`SecurityConfig` / 어노테이션) |
| :-: | :--- | :--- | :---: | :--- | :--- | :--- |
| 1 | `HelloController` | *(없음)* | `GET` | `/` | `hello` | `permitAll` |
| 2 | `AuthController` | `/api/auth` | `POST` | `/api/auth/signup/email` | `emailSignup` | `permitAll` (PortOne `verificationId` 검증) |
| 3 | `AuthController` | `/api/auth` | `POST` | `/api/auth/login` | `login` | `permitAll` |
| 4 | `AuthController` | `/api/auth` | `POST` | `/api/auth/logout` | `logout` | Principal 체크 (`null` 시 `401`) |
| 5 | `AuthController` | `/api/auth` | `POST` | `/api/auth/refresh` | `refresh` | `@CookieValue("refreshToken")` 체크 (`null` 시 `401`) |
| 6 | `AuthController` | `/api/auth` | `POST` | `/api/auth/oauth2/integrate` | `integrateSocialAccount` | Principal 체크 (`null` 시 `401`) |
| 7 | `ProfileController` | `/api/profile` | `GET` | `/api/profile/me` | `getMyProfile` | `@PreAuthorize("isAuthenticated()")` |
| 8 | `ProfileController` | `/api/profile` | `GET` | `/api/profile/me/full` | `getMyFullProfile` | `@PreAuthorize("isAuthenticated()")` |
| 9 | `ProfileController` | `/api/profile` | `PUT` | `/api/profile` | `updateProfile` | `@PreAuthorize("isAuthenticated()")` |
| 10 | `MyPageController` | `/api/mypage` | `GET` | `/api/mypage` | `getMyPage` | `anyRequest().authenticated()` |
| 11 | `SurveyController` | `/api/survey` | `POST` | `/api/survey/complete` | `completeSurvey` | `anyRequest().authenticated()` |
| 12 | `JobController` | `/api/jobs` | `GET` | `/api/jobs/keywords` | `getMainJobSummaries` | `permitAll` (`jobSummaries` 캐시) |
| 13 | `JobController` | `/api/jobs` | `GET` | `/api/jobs/{jobId}` | `getJobDetail` | `permitAll` (실시간 조회 + 카카오 좌표 변환) |
| 14 | `JobController` | `/api/jobs` | `GET` | `/api/jobs` | `searchJobs` | `permitAll` (`RateLimitFilter` + `jobSearchDynamic` 캐시) |
| 15 | `JobController` | `/api/jobs` | `GET` | `/api/jobs/recommendations` | `getRecommendedJobsForGrid` | 메서드 내부 Principal 체크 (`null` 시 `401`) |
| 16 | `JobController` | `/api/jobs` | `GET` | `/api/jobs/recommendations/survey` | `getRecommendedJobsForCarousel` | `@AuthenticationPrincipal` 사용 (`/api/jobs/**` `permitAll` 하위) |
| 17 | `ScrapJobController` | `/api/jobs` | `POST` | `/api/jobs/{jobId}/scrap` | `toggleScrap` | `@AuthenticationPrincipal` 사용 (`/api/jobs/**` `permitAll` 하위) |
| 18 | `ScrapController` | `/api/scraps` | `GET` | `/api/scraps` | `getScrapedJobs` | `anyRequest().authenticated()` (`jobDetail` 캐시 경유) |
| 19 | `ScrapController` | `/api/scraps` | `GET` | `/api/scraps/status` | `getScrapStatus` | `anyRequest().authenticated()` |
| 20 | `ResumeController` | `/api/resumes` | `GET` | `/api/resumes` | `getMyResumes` | `anyRequest().authenticated()` |
| 21 | `ResumeController` | `/api/resumes` | `GET` | `/api/resumes/{resumeId}` | `getResumeDetail` | `anyRequest().authenticated()` |
| 22 | `ResumeController` | `/api/resumes` | `POST` | `/api/resumes` | `createResume` | `anyRequest().authenticated()` |
| 23 | `ResumeController` | `/api/resumes` | `PUT` | `/api/resumes/{resumeId}` | `updateResume` | `anyRequest().authenticated()` |
| 24 | `ResumeController` | `/api/resumes` | `DELETE` | `/api/resumes/{resumeId}` | `deleteResume` | `anyRequest().authenticated()` |
| 25 | `WorkExperienceController` | `/api/resumes/{resumeId}/work-experiences` | `GET` | `/api/resumes/{resumeId}/work-experiences` | `getWorkExperiences` | `@PreAuthorize("isAuthenticated()")` |
| 26 | `WorkExperienceController` | `/api/resumes/{resumeId}/work-experiences` | `POST` | `/api/resumes/{resumeId}/work-experiences` | `createWorkExperience` | `@PreAuthorize("isAuthenticated()")` |
| 27 | `WorkExperienceController` | `/api/resumes/{resumeId}/work-experiences` | `PUT` | `/api/resumes/{resumeId}/work-experiences/{workExperienceId}` | `updateWorkExperience` | `@PreAuthorize("isAuthenticated()")` |
| 28 | `WorkExperienceController` | `/api/resumes/{resumeId}/work-experiences` | `DELETE` | `/api/resumes/{resumeId}/work-experiences/{workExperienceId}` | `deleteWorkExperience` | `@PreAuthorize("isAuthenticated()")` |
| 29 | `EducationController` | `/api/resumes/{resumeId}/educations` | `GET` | `/api/resumes/{resumeId}/educations` | `getEducations` | `@PreAuthorize("isAuthenticated()")` |
| 30 | `EducationController` | `/api/resumes/{resumeId}/educations` | `POST` | `/api/resumes/{resumeId}/educations` | `createEducation` | `@PreAuthorize("isAuthenticated()")` |
| 31 | `EducationController` | `/api/resumes/{resumeId}/educations` | `PUT` | `/api/resumes/{resumeId}/educations/{educationId}` | `updateEducation` | `@PreAuthorize("isAuthenticated()")` |
| 32 | `EducationController` | `/api/resumes/{resumeId}/educations` | `DELETE` | `/api/resumes/{resumeId}/educations/{educationId}` | `deleteEducation` | `@PreAuthorize("isAuthenticated()")` |
| 33 | `AwardController` | `/api/resumes/{resumeId}/awards` | `GET` | `/api/resumes/{resumeId}/awards` | `getAwards` | `@PreAuthorize("isAuthenticated()")` |
| 34 | `AwardController` | `/api/resumes/{resumeId}/awards` | `POST` | `/api/resumes/{resumeId}/awards` | `createAward` | `@PreAuthorize("isAuthenticated()")` |
| 35 | `AwardController` | `/api/resumes/{resumeId}/awards` | `PUT` | `/api/resumes/{resumeId}/awards/{awardId}` | `updateAward` | `@PreAuthorize("isAuthenticated()")` |
| 36 | `AwardController` | `/api/resumes/{resumeId}/awards` | `DELETE` | `/api/resumes/{resumeId}/awards/{awardId}` | `deleteAward` | `@PreAuthorize("isAuthenticated()")` |
| 37 | `CertificationController` | `/api/resumes/{resumeId}/certifications` | `GET` | `/api/resumes/{resumeId}/certifications` | `getCertifications` | `@PreAuthorize("isAuthenticated()")` |
| 38 | `CertificationController` | `/api/resumes/{resumeId}/certifications` | `POST` | `/api/resumes/{resumeId}/certifications` | `createCertification` | `@PreAuthorize("isAuthenticated()")` |
| 39 | `CertificationController` | `/api/resumes/{resumeId}/certifications` | `PUT` | `/api/resumes/{resumeId}/certifications/{certificationId}` | `updateCertification` | `@PreAuthorize("isAuthenticated()")` |
| 40 | `CertificationController` | `/api/resumes/{resumeId}/certifications` | `DELETE` | `/api/resumes/{resumeId}/certifications/{certificationId}` | `deleteCertification` | `@PreAuthorize("isAuthenticated()")` |
| 41 | `LanguageController` | `/api/resumes/{resumeId}/languages` | `GET` | `/api/resumes/{resumeId}/languages` | `getLanguages` | `@PreAuthorize("isAuthenticated()")` |
| 42 | `LanguageController` | `/api/resumes/{resumeId}/languages` | `POST` | `/api/resumes/{resumeId}/languages` | `createLanguage` | `@PreAuthorize("isAuthenticated()")` |
| 43 | `LanguageController` | `/api/resumes/{resumeId}/languages` | `PUT` | `/api/resumes/{resumeId}/languages/{languageId}` | `updateLanguage` | `@PreAuthorize("isAuthenticated()")` |
| 44 | `LanguageController` | `/api/resumes/{resumeId}/languages` | `DELETE` | `/api/resumes/{resumeId}/languages/{languageId}` | `deleteLanguage` | `@PreAuthorize("isAuthenticated()")` |
| 45 | `PortfolioController` | `/api/resumes/{resumeId}/portfolios` | `GET` | `/api/resumes/{resumeId}/portfolios` | `getPortfolios` | `@PreAuthorize("isAuthenticated()")` |
| 46 | `PortfolioController` | `/api/resumes/{resumeId}/portfolios` | `POST` | `/api/resumes/{resumeId}/portfolios` | `createPortfolio` | `@PreAuthorize("isAuthenticated()")` |
| 47 | `PortfolioController` | `/api/resumes/{resumeId}/portfolios` | `PUT` | `/api/resumes/{resumeId}/portfolios/{portfolioId}` | `updatePortfolio` | `@PreAuthorize("isAuthenticated()")` |
| 48 | `PortfolioController` | `/api/resumes/{resumeId}/portfolios` | `DELETE` | `/api/resumes/{resumeId}/portfolios/{portfolioId}` | `deletePortfolio` | `@PreAuthorize("isAuthenticated()")` |
| 49 | `CoverLetterController` | `/api/resumes/{resumeId}/cover-letters` | `POST` | `/api/resumes/{resumeId}/cover-letters` | `createCoverLetter` | `@PreAuthorize("isAuthenticated()")` |
| 50 | `CoverLetterController` | `/api/resumes/{resumeId}/cover-letters` | `GET` | `/api/resumes/{resumeId}/cover-letters` | `getCoverLetter` | `@PreAuthorize("isAuthenticated()")` |
| 51 | `CoverLetterController` | `/api/resumes/{resumeId}/cover-letters` | `PUT` | `/api/resumes/{resumeId}/cover-letters/{coverLetterId}` | `updateCoverLetter` | `@PreAuthorize("isAuthenticated()")` |
| 52 | `CoverLetterController` | `/api/resumes/{resumeId}/cover-letters` | `DELETE` | `/api/resumes/{resumeId}/cover-letters/{coverLetterId}` | `deleteCoverLetter` | `@PreAuthorize("isAuthenticated()")` |
| 53 | `ResumeAnalysisController` | `/api/v1/resumes` | `POST` | `/api/v1/resumes/{resumeId}/analyze` | `analyzeResume` | `anyRequest().authenticated()` |
| 54 | `FileController` | `/api/v1/files` | `POST` | `/api/v1/files/upload` | `uploadFiles` | `anyRequest().authenticated()` |
| 55 | `ChatController` | `/api/v1/chat` | `POST` | `/api/v1/chat` | `sendMessage` | `anyRequest().authenticated()` |
