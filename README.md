# 🚀 Illo-on (일로온) - AI 기반 커리어 데이터 중계 & BFF 백엔드 시스템

> **Illo-on (일로온)** 백엔드 시스템은 프론트엔드 클라이언트와 외부 AI 분석 엔진 사이에서 **데이터 경량화·캐싱(BFF 패턴 & Caffeine Cache), 비동기 병렬 AI 분석 중계, S3 파일 업로드·Presigned GET 조회 분리**, 그리고 **OAuth2 + JWT + PortOne 본인인증 계정 통합**을 담당하는 서버입니다. **AWS EC2(Ubuntu 24.04) 직접 배포** 환경 위에서 UFW 방화벽, Nginx 리버스 프록시, Spring Security·Bucket4j 필터로 이어지는 다중 방어선을 운영했습니다.
>
> 📄 코드·커밋 기반 상세 기술 레퍼런스: [`docs/PROJECT_REFERENCE.md`](./docs/PROJECT_REFERENCE.md)

---

## 🛠 1. 프로젝트 개요 및 기술 스택

- **핵심 목적**: AI 기반 이력서 진단·피드백 및 맞춤형 채용 공고 추천 서비스를 안정적으로 중계하기 위한 Backend-For-Frontend(BFF) 백엔드 구축
- **주요 기술 스택**:

| 구분 | 사용 기술 |
| :--- | :--- |
| **Language & Framework** | Java 21, Spring Boot 3.5.10, Spring Data JPA, QueryDSL 5.1.0 (Jakarta) |
| **Security & Traffic Control** | Spring Security, JWT (`jjwt 0.12.3`), OAuth2 Client (Kakao, Naver, Google), PortOne v2 API, Bucket4j 8.10.1 |
| **Cache & Database** | Caffeine Cache (Local In-Memory 4종), PostgreSQL (Production), H2 (Test) |
| **Cloud & Storage** | AWS EC2 (Ubuntu 24.04) 직접 배포, AWS S3 (`spring-cloud-aws-starter-s3:3.1.1`) |
| **Infra & DevOps** | Nginx (EC2 직접 구성 Reverse Proxy), UFW (OS Firewall), Shell Script (`deploy.sh`), Swagger (`springdoc 2.8.9`) |

---

## 🏗 2. 시스템 아키텍처 (System Architecture)

![System Architecture](./docs/architecture.png)

- **Client Layer**: 웹 프론트엔드(Vercel)가 HTTPS로 통신하며, JWT Access Token(Authorization Header)과 `HttpOnly`·`Secure` Refresh Token(Cookie)으로 인증 상태를 관리합니다.
- **AWS EC2 (Ubuntu 24.04) Edge & Security**: 보안 그룹과 OS 레벨 UFW 방화벽에서 `22, 80, 443` 포트만 개방해 외부 악성 IP 접근을 차단하고, EC2에 직접 구성한 Nginx가 HTTPS 종료·`:8080` 프록시 포워딩·`X-Real-IP` 헤더 전달을 수행합니다.
- **Spring Boot 3.5.10 WAS**: `MaliciousBotTarpitFilter`·`JwtAuthenticationFilter`·Bucket4j `RateLimitFilter`를 거쳐 채용 공고 BFF(Caffeine 캐시 4종), 이력서 AI 비동기 병렬 분석(트랜잭션 분리), OAuth2·PortOne 계정 통합, S3 파일 처리를 조율합니다.
- **Data & External Services**: EC2 내 PostgreSQL(`open-in-view=false`, `Resume` 애그리거트 중심 15개 엔티티), AWS S3(서버 업로드 / 30분 Presigned GET 조회), 외부 AI 서버(`RestClient` 30초 타임아웃), OAuth2·PortOne·Kakao Local API와 연동합니다.

---

## ⚡ 3. 핵심 기능 및 동작 파이프라인

### ① 인증 및 다중 소셜 로그인 통합 파이프라인
1. **일반 로그인 및 토큰 재발급**: `POST /api/auth/login` 인증 시 JWT Access Token과 `HttpOnly`·`Secure` Refresh Token 쿠키(`path=/api/auth/refresh`)를 발급하고, 만료 시 `POST /api/auth/refresh`에서 쿠키와 DB `RefreshToken`을 대조해 재발급합니다. (`UserDetailsImpl`이 `UserDetails`와 `OAuth2User`를 동시 구현하여 일반·소셜 인증 주체를 단일화)
2. **소셜 인증 및 신규 유저 판별**: 카카오·네이버·구글 OAuth2 로그인 성공 시 `OAuth2SuccessHandler`가 DB의 본인인증 연계정보 보유 여부(`user.getCi() == null`)로 `isNewUser`를 판별하여 프론트엔드로 리다이렉트합니다.
3. **PortOne v2 휴대폰 본인인증 및 계정 통합**: 신규 소셜 유저(`isNewUser=true`)가 본인인증 후 `verificationId`와 함께 `POST /api/auth/oauth2/integrate`를 호출하면, `PortOneService`가 PortOne v2 API를 조회해 `CI`를 검증하고 `AuthService.integrateSocialAccount`가 동일 `CI`의 기존 회원 계정에 소셜 연동을 병합(Merge)하거나 정식 회원으로 승격합니다.

### ② 이력서 AI 분석 비동기 병렬 호출 및 트랜잭션 분리 파이프라인
1. **무트랜잭션 조회 및 텍스트 조합**: `POST /api/v1/resumes/{resumeId}/analyze` 요청 시 `ResumeAnalysisApplicationService.analyzeAndSave`는 외부 AI 응답 대기 중 DB 커넥션 풀 고갈(Starvation)을 방지하기 위해 `@Transactional` 없이 이력서를 조회하고 분석용 텍스트를 생성합니다.
2. **전용 스레드 풀 병렬 호출·병합**: `AiResumeAnalysisService`가 전용 스레드 풀(`aiAnalysisExecutor`: Core 10, Max 30, Queue 100)을 통해 `/resume/analyze/feedback`과 `/resume/analyze/activities` 두 엔드포인트를 `CompletableFuture.supplyAsync`로 병렬 호출하고 `thenCombine`으로 응답을 단일 DTO에 결합합니다.
3. **최소 구간 트랜잭션 저장 및 예외 처리**: 직렬화된 분석 결과를 DB에 저장할 때만 별도 `@Service` 빈으로 분리된 `AiResumeFeedbackSaveService.saveFeedback`(`@Transactional`)을 호출하여 커넥션 점유 시간을 최소화합니다. AI 서버 `4xx`/`5xx` 및 통신 오류는 `AiAnalysisRequestException`(`400`)과 `AiServerException`(`502`)으로 구분해 `GlobalExceptionHandler`에서 표준 에러 포맷으로 반환합니다.

### ③ 채용 공고 BFF 조회·캐싱·방어 파이프라인
1. **요청 처리율 제한 (Rate Limiting)**: `GET /api/jobs` 요청 유입 시 `RateLimitFilter`(Bucket4j)가 `X-Forwarded-For` 기준 클라이언트 **IP당 초당 5회**로 호출을 제한하며, 초과 시 즉시 `429 Too Many Requests`를 반환합니다.
2. **Caffeine 로컬 캐시 4종 조회**: `JobBffService` 및 별도 캐시 빈 `JobDetailCacheService`(Self-invocation 프록시 우회 방지)가 로컬 캐시를 우선 확인하며, **캐시 적중 시 외부 AI 서버 호출 없이 반환 (정량 수치는 미측정)**합니다.
3. **BFF 경량화 및 N+1 해결**: 캐시 미스 시에만 `RestClient`(Connect/Read 타임아웃 각 30초)로 외부 AI 서버를 호출해 프론트엔드 전용 경량 DTO로 가공합니다. 맞춤 추천 공고의 스크랩 여부는 유저 스크랩 목록을 일괄 조회한 뒤 `Set<String>` 메모리 매핑으로 판별하고, 마이페이지(`MyPageFacade`)는 `left join fetch` 단일 쿼리(`UserRepository.findByIdWithProfile`)와 무트랜잭션 조율로 N+1 및 커넥션 점유 문제를 해결했습니다.

#### 📊 `CacheConfig` Caffeine 로컬 캐시 4종 명세 (`expireAfterWrite`, `recordStats` 공통 적용)

| 캐시 이름 (`cacheName`) | 적용 대상 및 용도 | TTL | 최대 개수 (`maximumSize`) |
| :--- | :--- | :---: | :---: |
| **`jobSummaries`** | 메인 홈 공고 요약 Top 30 리스트 (`JobBffService.getJobSummaries`, 키: `'main_top_30'`) | 10분 | 1개 |
| **`jobSearch`** | 지역별 공고 검색 결과 캐시 (`CacheConfig.CacheType`에 정의된 지역 단위 캐시 정책) | 10분 | 100개 |
| **`jobSearchDynamic`** | 다중 조건(키워드·지역·직군·경력·학력·페이징) 동적 공고 검색 (`JobBffService.searchJobs`, 키: `#condition.toCacheKey()`) | 10분 | 500개 |
| **`jobDetail`** | 스크랩 목록 매핑용 개별 공고 상세 조회 (`JobDetailCacheService.getJobDetailCached`, 키: `#jobId`) | 30분 | 1,000개 |

### ④ S3 파일 업로드 및 조회 분리 파이프라인
- **업로드 (`POST /api/v1/files/upload`)**: **업로드는 `S3UploadService`가 서버 경유로 처리**합니다. 멀티파트 파일의 허용 확장자(`pdf`, `jpg`, `jpeg`, `png`, `gif`, `bmp`, 최대 `50MB`)를 검증한 뒤 `S3Template`을 통해 AWS S3(`resumes/{UUID}.{확장자}`)에 적재하고 객체 URL 목록을 반환합니다.
- **조회 (`ResumeService` → `S3PresignedUrlService`)**: **조회는 `S3PresignedUrlService`가 유효기간 30분 Presigned GET URL 발급** 방식으로 처리합니다. DB에 저장된 S3 URL에서 객체 키를 추출해 30분간 유효한 서명 URL을 발급하며, 클라이언트가 S3에서 직접 파일을 다운로드합니다.

---

## 🛡 4. 인프라 운영·보안 및 배포 자동화

본 서비스는 **AWS EC2(Ubuntu 24.04) 직접 배포** 환경으로 일원화하여 운영했습니다.

### 1) UFW 방화벽 최소 포트 개방 및 악성 IP 차단
- 외부 인바운드는 `22(SSH)`, `80(HTTP)`, `443(HTTPS)`만 허용하고 WAS(`8080`)와 PostgreSQL(`5432`) 포트는 외부 노출을 차단했습니다.
- 운영 중 무차별 스캔 공격을 시도한 외부 공격 IP(`<ATTACKER_IP>`)를 탐지하여 UFW 규칙으로 패킷 접근을 차단했습니다:
  ```bash
  sudo ufw deny from <ATTACKER_IP> to any && sudo ufw reload
  ```

### 2) Nginx 설정 구분 (EC2 서버 직접 구성 vs 저장소 내 설정 파일)
- **EC2 서버 직접 구성**: EC2(Ubuntu 24.04) 내부 Nginx 설정 파일에서 `proxy_pass http://127.0.0.1:8080;` 포워딩 및 클라이언트 원본 IP 추적용 `X-Real-IP`, `X-Forwarded-For`, `X-Forwarded-Proto` 헤더 전달(`server.forward-headers-strategy=native` 연동)을 직접 구성했습니다.
- **저장소 내 `.platform/nginx/conf.d/proxy.conf`**: 본 저장소에 포함된 해당 파일에는 리버스 프록시 블록이 아니라, 멀티파트 업로드 크기 제한(`50MB`)과 일치시키기 위한 아래 단일 지시어만 정의되어 있습니다:
  ```nginx
  client_max_body_size 50M;
  ```

### 3) 빌드·배포 스크립트 (`deploy.sh`)
- `deploy.sh`는 **기존 프로세스 종료(`kill -9`) 후 재시작하는 빌드·배포 자동화 스크립트**입니다. `pgrep`으로 구동 중인 JAR 프로세스를 찾아 종료한 뒤 `./gradlew clean build -x test` 빌드 및 `nohup java -jar` 백그라운드 기동을 순차 수행합니다. (무중단 배포 구성이 아니며 재기동 시 짧은 순단이 발생합니다.)

---

## 📑 5. API 명세서 요약 (API Specification)

실제 컨트롤러(`src/main/java/com/career/analytics/controller/`, 총 19개 컨트롤러) 기준 엔드포인트 명세입니다.

| 도메인 (Controller) | HTTP Method | URI | 설명 |
| :--- | :---: | :--- | :--- |
| **Health (`HelloController`)** | `GET` | `/` | 서버 상태 확인 응답 반환 |
| **Auth (`AuthController`)** | `POST` | `/api/auth/signup/email` | PortOne 본인인증 기반 이메일 회원가입 및 토큰 발급 |
| **Auth (`AuthController`)** | `POST` | `/api/auth/login` | 이메일 로그인 및 Access/Refresh 토큰 발급 |
| **Auth (`AuthController`)** | `POST` | `/api/auth/logout` | DB Refresh Token 삭제 및 쿠키 만료 처리 |
| **Auth (`AuthController`)** | `POST` | `/api/auth/refresh` | 쿠키 Refresh Token 검증 후 Access Token 재발급 |
| **Auth (`AuthController`)** | `POST` | `/api/auth/oauth2/integrate` | 소셜 계정 PortOne 본인인증(`verificationId`) 검증 및 계정 통합 |
| **Profile (`ProfileController`)** | `GET` | `/api/profile/me` | 내 프로필 단독 조회 |
| **Profile (`ProfileController`)** | `GET` | `/api/profile/me/full` | 내 계정(`Users`) + 프로필(`Profile`) 통합 조회 |
| **Profile (`ProfileController`)** | `PUT` | `/api/profile` | 내 프로필 정보 수정 |
| **MyPage (`MyPageController`)** | `GET` | `/api/mypage` | 마이페이지 프로필 카드 및 스크랩 공고(6개 페이징) 통합 조회 |
| **Survey (`SurveyController`)** | `POST` | `/api/survey/complete` | 사전 설문조사 완료 상태(`true`) 처리 |
| **Job BFF (`JobController`)** | `GET` | `/api/jobs/keywords` | 메인 홈 공고 요약 Top 30 조회 (`jobSummaries` 캐시) |
| **Job BFF (`JobController`)** | `GET` | `/api/jobs` | 다중 조건 공고 동적 검색 (`RateLimitFilter` + `jobSearchDynamic` 캐시) |
| **Job BFF (`JobController`)** | `GET` | `/api/jobs/{jobId}` | 특정 공고 상세 실시간 조회 및 카카오 주소 좌표 변환 |
| **Job BFF (`JobController`)** | `GET` | `/api/jobs/recommendations` | 설문 기반 맞춤 추천 공고 상위 5개 조회 (그리드용) |
| **Job BFF (`JobController`)** | `GET` | `/api/jobs/recommendations/survey` | 설문 기반 맞춤 추천 공고 상위 12개 조회 (캐러셀용) |
| **Scrap (`ScrapJobController`)** | `POST` | `/api/jobs/{jobId}/scrap` | 채용 공고 스크랩 등록/취소 토글 |
| **Scrap (`ScrapController`)** | `GET` | `/api/scraps` | 내가 스크랩한 채용 공고 페이징 조회 (`jobDetail` 캐시 경유) |
| **Scrap (`ScrapController`)** | `GET` | `/api/scraps/status` | 오늘의 스크랩 현황(전체·신규 3일 내·마감 D-3 내) 집계 조회 |
| **Resume (`ResumeController`)** | `GET`, `POST` | `/api/resumes` | 내 이력서 목록 조회 / 새 이력서 일괄 생성 |
| **Resume (`ResumeController`)** | `GET`, `PUT`, `DELETE` | `/api/resumes/{resumeId}` | 특정 이력서 상세 조회 / 일괄 수정 / 삭제 |
| **WorkExp (`WorkExperienceController`)** | `GET`, `POST` | `/api/resumes/{resumeId}/work-experiences` | 이력서별 경력 목록 조회 / 추가 |
| **WorkExp (`WorkExperienceController`)** | `PUT`, `DELETE` | `/api/resumes/{resumeId}/work-experiences/{workExperienceId}` | 특정 경력 수정 / 삭제 |
| **Education (`EducationController`)** | `GET`, `POST` | `/api/resumes/{resumeId}/educations` | 이력서별 학력 목록 조회 / 추가 |
| **Education (`EducationController`)** | `PUT`, `DELETE` | `/api/resumes/{resumeId}/educations/{educationId}` | 특정 학력 수정 / 삭제 |
| **Award (`AwardController`)** | `GET`, `POST` | `/api/resumes/{resumeId}/awards` | 이력서별 수상 목록 조회 / 추가 |
| **Award (`AwardController`)** | `PUT`, `DELETE` | `/api/resumes/{resumeId}/awards/{awardId}` | 특정 수상 내역 수정 / 삭제 |
| **Cert (`CertificationController`)** | `GET`, `POST` | `/api/resumes/{resumeId}/certifications` | 이력서별 자격증 목록 조회 / 추가 |
| **Cert (`CertificationController`)** | `PUT`, `DELETE` | `/api/resumes/{resumeId}/certifications/{certificationId}` | 특정 자격증 수정 / 삭제 |
| **Language (`LanguageController`)** | `GET`, `POST` | `/api/resumes/{resumeId}/languages` | 이력서별 어학 목록 조회 / 추가 |
| **Language (`LanguageController`)** | `PUT`, `DELETE` | `/api/resumes/{resumeId}/languages/{languageId}` | 특정 어학 성적 수정 / 삭제 |
| **Portfolio (`PortfolioController`)** | `GET`, `POST` | `/api/resumes/{resumeId}/portfolios` | 이력서별 포트폴리오 목록 조회 / 추가 |
| **Portfolio (`PortfolioController`)** | `PUT`, `DELETE` | `/api/resumes/{resumeId}/portfolios/{portfolioId}` | 특정 포트폴리오 수정 / 삭제 |
| **CoverLetter (`CoverLetterController`)** | `GET`, `POST` | `/api/resumes/{resumeId}/cover-letters` | 이력서별 자기소개서 단건 조회 / 작성 |
| **CoverLetter (`CoverLetterController`)** | `PUT`, `DELETE` | `/api/resumes/{resumeId}/cover-letters/{coverLetterId}` | 특정 자기소개서 수정 / 삭제 |
| **Resume AI (`ResumeAnalysisController`)** | `POST` | `/api/v1/resumes/{resumeId}/analyze` | 이력서 AI 비동기 병렬 분석 및 피드백 결과 DB 저장 |
| **File (`FileController`)** | `POST` | `/api/v1/files/upload` | 서버 경유 S3 멀티파트 파일 업로드 (`S3UploadService`) |
| **Chatbot (`ChatController`)** | `POST` | `/api/v1/chat` | 사용자 프로필 바인딩 기반 AI 챗봇 대화 중계 |

---

### 🛡 보안 마스킹 안내 (Security Notice)
> 본 문서에 기술된 IP 주소, AWS 리소스 식별자 및 시크릿 키 값은 보안 준수 방침에 따라 `<ATTACKER_IP>`, `[MASKED]`, `<SECRET_KEY>` 등으로 마스킹 처리되었습니다.
