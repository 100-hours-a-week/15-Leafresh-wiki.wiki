API 설계
=
[Leafresh API 설계 바로가기](https://docs.google.com/spreadsheets/d/1fjbgLy26XgWpwD8rlYY179Z9ogdjVgC2CzIwbFQ2C8g/edit?usp=sharing)

# 1. REST 핵심 원칙

## 1.1 Uniform Interface (일관된 인터페이스)

- **명사 기반 URI**
    - 리소스는 도메인 개념 그대로 표현: `/posts`, `/challenges/group/{challengeId}/verifications`
    - 잘못된 예: `/getPostList`, `/submitVerification`
- **HTTP 메서드 명확한 역할 부여**
    - `GET`: 조회만 허용, 데이터 변경 금지
    - `POST`: 리소스 생성, 비멱등성 허용
    - `PUT`: 전체 리소스 교체
    - `PATCH`: 일부 필드만 수정 (JSON Merge Patch 형식 지향)
    - `DELETE`: 리소스 삭제, soft delete 우선 적용
- **사례 기반 문제 예방**
    - `GET`에서 좋아요 증가 같은 부작용 로직 절대 금지
    - `DELETE`는 멱등성 보장 → 여러 번 호출해도 동일한 상태 유지

## 1.2 Stateless (무상태성)

- **요청은 항상 완결된 컨텍스트 포함**
    - `Authorization` 헤더에 토큰, `Accept-Language`, `X-Leafresh-Version` 등 필수 정보 포함
    - 서버는 세션 저장 금지, 확장성 저하 원인
- **이미지 업로드 처리 방식**
    - Leafresh는 업로드 용량을 **5MB 이하로 제한**하고 있으며, 모든 이미지 업로드는 **Presigned URL 방식**을 통해 단일 요청으로 처리되므로, **청크 방식 업로드 및 상태 추적 API는 사용하지 않음**

---

# 2. URI 설계

| 설계 요소 | 규칙 및 예시 | 이유 및 고려사항 |
| --- | --- | --- |
| 명사 vs 동사 | `/posts`, `/comments` (O) vs `/getPostList` (X) | REST에서 메서드가 동작을 표현 |
| 복수형 컬렉션 | `/challeges/group`, `/products` | 일관성, Swagger 자동화에 유리 |
| 계층 구조 | `/posts/{postId}/comments` | 종속 관계 명확하게 표현 |
| 하이픈 구분 | `/s3/images/presigned-url` | snake_case, camelCase 지양 |
| 필터/정렬 | `ex) /api/challenges/group?input="검색값"&cateogry="제로웨이스트"&cursorId=10` | ORM 바인딩 활용 시 SQL Injection 예방 가능 |
| 특수 작업 | `/challenges/group/{challengeId}` (PATCH) | 명확한 목적 구분, PUT/PATCH 동작과 분리 |

---

# 3. HTTP 메서드 및 상태 코드

| 메서드 | 용도 | 상태 코드 | 예시 |
| --- | --- | --- | --- |
| GET | 조회 | 200, 204, 404, 500 | `GET /api/challenges/group/{challengeId}` |
| POST | 생성 | 200, 201, 400, 401, 403, 500 | `POST /api/comments` |
| PUT | 전체 리소스 교체 | 200, 400, 401, 403, 404, 500 | `PUT /api/posts/{postId}/comments/{commentId}` |
| PATCH | 부분 리소스 수정 | 200, 204, 400, 401, 403, 500 | `PATCH /api/members` |
| DELETE | 삭제 | 204, 401, 403, 404, 500 | `DELETE /api/posts/{postId}` |

## 상태 코드 요약

- `200 OK`: 조회, 수정 결과
- `201 Created`: 생성 성공, `Location` 헤더 포함
- `204 No Content`: 삭제 또는 본문 없음 응답
- `400 Bad Request`: 필수값 누락, 형식 오류
- `401 Unauthorized`: 인증 실패
- `403 Forbidden`: 권한 없음
- `404 Not Found`: 리소스 없음

---

# 4. 요청/응답 모델

## 4.1 요청 헤더 및 인증 방식

Leafresh는 인증 정보를 **HttpOnly + Secure 쿠키** 기반으로 전달하며, JavaScript 접근을 차단해 XSS에 강한 구조로 설계

```
Set-Cookie: accessToken=JWT값; Path=/; HttpOnly; Secure; SameSite=Strict
```

- `HttpOnly`: JavaScript에서 쿠키 접근 차단 → XSS 방어
- `Secure`: HTTPS에서만 쿠키 전송
- `SameSite=Strict`: CSRF 공격 방지
- `Path=/`: 전체 경로에 쿠키 유효
- 모든 요청에는 쿠키가 자동 포함되므로, 프론트엔드에서는 withCredentials: true 설정필요

## 4.2 공통 성공 응답

```text
{
  "status": 200,
  "message": /* 성공 메세지 */,
  "data": {
    /* 리소스 표현 */
  }
}
```

- `status`: HTTP 상태 코드
- `message`: 사용자에게 표시할 수 있는 응답 메시지
- `data`: 실제 리턴할 리소스 또는 결과 값

## 4.3 공통 에러 응답

```text
{
  "status": 4XX or 5XX,
  "message": /* 실패 메세지 */,
  "data": null
}
```

- `status`: HTTP 상태 코드
- `message`: 에러 메시지 (사용자 노출 가능 문구)
- `data`: 항상 `null` (프론트에서는 에러 처리 전용으로 활용)

---

# 5. Validation & 오류 처리

- **입력 검증**
    - Bean Validation (`@Valid`, `@NotNull`, `@Pattern`)으로 1차 방어
    - 커스텀 예외 → `@ControllerAdvice`로 포맷 일관화
- **비즈니스 예외**
    - 인증 중복, 인증 시간 외 시도, 이미 삭제된 리소스 접근 등은 주로 `400`, `403`, `404`로 처리

---

# 6. 보안 강화

| 항목 | 방식 |
| --- | --- |
| **TLS** | TLS 1.2 이상 강제 적용 |
| **인증** | JWT 기반 인증, HttpOnly + Secure 쿠키에 Access Token 저장 |
| **Refresh Token** | DB에 저장, HttpOnly 쿠키와 매칭하여 검증 |
| **로그아웃** | Redis 블랙리스트 + Bloom Filter로 Access Token 무효화 |
| **CSRF 방어** | 쿠키 인증 + `SameSite=Strict` 설정으로 CSRF 방지 |
| **CORS** | 허용 도메인 명시 + `Access-Control-Allow-Credentials: true` 설정 |
| **CSP (Content Security Policy)** | 외부 스크립트 차단: `default-src 'self'` 등으로 설정 |
| **운영 알림** | 보안 이벤트 발생 시 Discord Webhook으로 실시간 알림 전송 |

---

# 7. 성능 최적화

- **좋아요 수 캐싱**: Redis로 캐싱 후 일정 시간마다 비동기 반영
- **인기 게시글/챌린지 캐싱**: 조회 수/좋아요 기반 캐싱
- **Presigned URL 업로드**: 이미지 업로드는 직접 S3 전송 방식
- **커서 기반 페이지네이션**: `/posts?cursorId=123&isze=10`
- **ETag/Last-Modified**: 추후 조건부 GET 검토 중

---

# 8. 문서화 & 자동화

- **Swagger 3.0** (OpenAPI)
    - `/swagger-ui.html`
- **스펙 검증 도구**
    - `swagger-cli`, `speccy`, `Stoplight`
- **계약 테스트**
    - Postman → `Newman`으로 CI 연동
    - 실무 확대 시 `Pact` 적용 가능

---

# 9. 모니터링 & 로깅

| 항목 | 내용 |
| --- | --- |
| **로깅** | Google Cloud Ops Agent를 GCE 인스턴스에 설치하여 애플리케이션 로그를 Cloud Logging으로 전송- 모든 요청에 Correlation ID 부여- JSON 기반 구조화 로그 포맷 채택 |
| **모니터링 도구** | Ops Agent를 통해 GCE 메트릭을 Cloud Monitoring으로 수집하고, 추가로 Prometheus + Grafana를 통해 애플리케이션 지표 시각화 |
| **알림 도구** | Cloud Monitoring의 Alerting 기능과 Discord Webhook을 연동하여, 에러/지연/성능 이슈 발생 시 실시간 알림 전송 |

## 세부 구조 요약

- **Ops Agent (GCE)**:
    - `gcloud` 명령어로 설치
    - 애플리케이션 로그 → **Cloud Logging**
    - 시스템/앱 메트릭 → **Cloud Monitoring**
- **Cloud Monitoring**:
    - 모니터링 + **Alerting 규칙 설정**
    - Discord Webhook 연동하여 **Slack 대체 알림 시스템 구축**
- **Prometheus + Grafana** *(보조 시스템)*:
    - 인프라 및 앱의 **세부 지표 수집 및 커스텀 대시보드 구성**
    - (예: Redis 캐시 히트율, JVM 메트릭 등)

---

# 10. 테스트 전략

| 구분 | 도구 | 설명 |
| --- | --- | --- |
| **단위 테스트** | JUnit5, Mockito | 서비스 계층의 개별 유닛 로직 검증 |
| **통합 테스트** | SpringBootTest, TestContainers | 실제 DB와 통합된 환경에서의 서비스 및 DAO 계층 검증 |
| **E2E 테스트** | Postman, Newman | API 흐름 단위 테스트, 프론트와 연동된 사용자 시나리오 검증, CI 연동 가능 |
| **정적 분석** | SonarLint, SonarQube, IDE Linter | 코드 품질 점검 및 잠재적 버그 탐지, CI 연동 가능 |
| **API 문서 검증** | Spring REST Docs, Swagger Validator | API 요청/응답의 스펙 검증 및 문서 자동화 |
| **CI 테스트 자동화** | GitHub Actions, Jenkins | PR 생성 시 테스트 자동 실행 및 결과 알림 |
| **성능 테스트** | Apache JMeter, k6 | 인증 요청 및 게시글 처리 등의 부하 테스트 |
| **보안 테스트** *(선택)* | OWASP ZAP, Snyk | XSS, CSRF, 민감 정보 노출 등의 기본 보안 취약점 검사 |