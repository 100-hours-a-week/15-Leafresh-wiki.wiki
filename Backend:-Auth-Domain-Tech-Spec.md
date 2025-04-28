# **배경 (Background)**

- **프로젝트 목표 (Objective):** 카카오 소셜 로그인 및 자체 JWT 발급 기반의 하이브리드 인증 시스템을 구현하여 인증 속도를 향상시키고 보안성을 확보함.
    - **Key Result 1:** 소셜 로그인 성공률 98% 이상 유지
    - **Key Result 2:** Refresh Token 재발급 성공률 100% 유지
    - **Key Result 3:** Redis 블랙리스트 기반 로그아웃 처리 성공률 100%
- **문제 정의 (Problem):**
    - 클라이언트가 직접 소셜 로그인 인증 과정을 수행하면서 인증 상태의 유지가 어려움
    - Refresh Token 만료 또는 탈취에 따른 보안 리스크 존재
    - accessToken 무효화를 위한 서버 측 세션 관리 필요
- **가설 (Hypothesis):** OAuth2 인증 후 자체 JWT를 발급하고, Refresh Token을 Redis 및 DB에 저장하면 인증 흐름의 유연성과 보안성을 모두 확보할 수 있다.

# **목표가 아닌 것 (Non-goals) (Optional)**

- 일반 회원가입 및 비밀번호 기반 인증은 이번 범위에 포함되지 않음
- 관리자 계정 관리 및 권한 시스템은 별도 도메인에서 다룸
- 이메일 인증 기반 추가 보안 인증(2FA)은 본 구현 범위에서 제외

# **설계 및 기술 자료 (Architecture and Technical Documentation)**

### 시스템 흐름 요약

```
[Client]
  └── GET /oauth/{provider} 요청 → 소셜 로그인 리다이렉션
  ←── 소셜 로그인 완료 후 /oauth/{provider}/callback 호출됨
  ←── 자체 JWT 발급 + accessToken Set-Cookie 전달
  └── 이후 요청 시 Cookie 기반 인증

[Backend]
  └── 인증 성공 시 accessToken + refreshToken 발급
      └── accessToken: JWT, 30분
      └── refreshToken: Redis + refresh_token 테이블 저장, 2주
  └── 로그아웃 시 accessToken Redis 블랙리스트 등록 + refreshToken 삭제
  └── 토큰 만료 시 /auth/token/reissue 통해 재발급

[Storage]
  └── Redis: accessToken 블랙리스트 저장 (TTL 기반)
  └── MySQL:
        ├── members: 회원 프로필/역할/나뭇잎 포인트 등 핵심 정보
        ├── oauth: 소셜 로그인 식별자(provider, provider_id) 관리, 생성일(created_at) 및 탈퇴 처리(deleted_at) 포함
        └── refresh_token: 재발급용 토큰 저장
```

## API 명세

### **소셜 로그인 요청**

- **API 명세**
    - `GET /oauth/{provider}`
    - ex) `/oauth/kakao`
- **권한**
    - 비인증 사용자
- **요청 파라미터**
    - `provider: String` (ENUM) – 필수 (`kakao`, `google`, `naver` 등)
- **구현 상세**
    1. provider를 기준으로 OAuth2 인증 URL 생성 (Spring Security OAuth2 Client의 `OAuth2AuthorizationRequestRedirectFilter` 활용)
    2. 302 Found 응답으로 프론트엔드/브라우저가 해당 인증 페이지로 리다이렉트
    3. 리소스를 변경하지 않으므로 GET 사용

### **소셜 로그인 콜백**

- **API 명세**
    - `GET /oauth/{provider}/callback`
- **권한**
    - 비인증 사용자
- **요청 파라미터**
    - `code: String` (OAuth 인증 코드) – 카카오 등에서 전달됨
- **구현 상세**
    1. 인가 코드로 `access_token` 요청 (카카오 API)
    2. 카카오 사용자 정보 조회 (email, nickname, id 등)
    3. 기존 회원인지 확인
        - `oauth` 테이블에서 (`provider`, `provider_id`) 조합으로 조회
        - `deleted_at IS NULL` 조건 포함
            - **존재 O** → `member_id`로 회원 조회 → 로그인 처리
            - **존재 O but deleted_at IS NOT NULL** → soft delete 상태 → 복구 처리 후 로그인
            - **존재 X** → 신규 회원가입 처리
    4. JWT accessToken, refreshToken 생성
        - accessToken → HttpOnly 쿠키에 Set
        - refreshToken → Redis + `refresh_token` 테이블 저장
    5. 사용자 정보를 응답 body에 포함하여 return
- **트랜잭션 처리**
    - 회원이 처음 로그인하는 경우 회원가입까지 포함 → 트랜잭션 사용

### **닉네임 중복 검사**

- **API 명세**
    - `GET /api/members/nickname?input={nickname}`
- **권한**
    - 비인증/인증 사용자 모두 접근 가능
- **요청 파라미터**
    - `input: String` – 닉네임
- **구현 상세**
    1. 입력된 닉네임의 존재 여부를 DB에서 조회
    2. 응답 필드 `isDuplicated: true/false` 포함
    3. 닉네임 규칙 (길이 등) 사전 검사
- **트랜잭션:** 없음

### **로그아웃**

- **API 명세**
    - `DELETE /oauth/{provider}/token`
- **권한**
    - 인증된 사용자 (`HttpOnly accessToken 필요`)
- **요청 파라미터**
    - `provider: String` – 로그아웃하려는 소셜 플랫폼
- **구현 상세**
    1. HttpOnly 쿠키에서 accessToken 추출
    2. accessToken을 Redis 블랙리스트에 등록 (TTL은 남은 유효시간 기준)
    3. refreshToken 테이블에서 해당 사용자 토큰 삭제
    4. 프론트엔드에 `Set-Cookie: accessToken=; Max-Age=0` 응답

### **토큰 재발급**

- **API 명세**
    - `POST /auth/token/reissue`
- **권한**
    - 비인증 사용자 (accessToken 만료 상태)
- **구현 상세**
    1. HttpOnly 쿠키에서 refreshToken 추출
    2. Redis → refresh_token 테이블 순서로 존재 여부 확인
    3. 유효하다면 새로운 accessToken 발급
        - 기존 accessToken은 블랙리스트에 등록하거나 폐기하지 않음 (선택)
    4. 응답 시 `Set-Cookie: new-accessToken; HttpOnly` 설정
    5. 남은 만료 시간 정보를 프론트가 참고할 수 있도록 exp claim을 담음

### **회원 탈퇴**

- **API 명세**
    - `DELETE /api/members`
- **권한**
    - 인증된 사용자
- **트랜잭션:** 있음 (탈퇴 처리 + 토큰 삭제 포함)
- **구현 상세**
    1. `members.deleted_at`, `oauth.deleted_at` 모두 갱신 (Soft Delete 처리)
        - 회원 탈퇴 시 해당 사용자의 oauth 레코드에서도 deleted_at을 업데이트하여 동일 provider/provider_id로의 중복 가입을 방지하고, 추후 복구 시 활용
    2. `refresh_token` 테이블 해당 사용자 항목 삭제
    3. Redis의 accessToken 블랙리스트 등록
    4. 향후 복구 가능성을 고려하여 실제 데이터는 물리 삭제하지 않음
    5. 탈퇴 후 사용자 세션 종료를 위해 accessToken 제거 응답

## 데이터베이스 스키마 (ERD)

![스크린샷 2025-04-28 오후 1.15.35.png](attachment:9dd0fa36-fe7b-43bc-ac2e-7b15778411a9:스크린샷_2025-04-28_오후_1.15.35.png)

![스크린샷 2025-04-28 오후 5.20.29.png](attachment:b06c6ed2-e8de-4abc-86aa-ebec10852405:스크린샷_2025-04-28_오후_5.20.29.png)

![스크린샷 2025-04-28 오전 11.44.51.png](attachment:2d49574f-1aeb-49f5-9b79-8a483cec54e9:스크린샷_2025-04-28_오전_11.44.51.png)

## **사용 기술 (Optional)**

- **Backend:** Java / Spring Boot 3.4.5, Spring Security + OAuth2 Client, jjwt (JWT 발급 및 검증)
- **Database:** MySQL 8.0.41 (회원 및 토큰 정보 저장)
- **Cache:** Redis 7.x (AccessToken 블랙리스트 및 TTL 관리)
- **Scheduler:** Spring Scheduler (블랙리스트 및 탈퇴 사용자 정리)

# **이외 고려사항들 (Other Considerations) (Optional)**

- **보안**
    - accessToken은 HttpOnly 쿠키로 전달
    - presigned URL 등 다른 도메인 연동 시에도 쿠키 기반 인증 적용
- **블랙리스트 TTL 설정**
    - Redis에 저장된 accessToken은 만료 시간까지 자동 삭제
- **RefreshToken 관리 정책**
    - Refresh Token은 DB에만 저장하며, 재발급 시 DB 조회를 통해 유효성을 검증함. Redis는 로그아웃된 accessToken만 관리함.
- **회원 탈퇴 시 토큰 무효화**
    - 탈퇴 시 모든 refreshToken 제거, accessToken 즉시 무효화

# **함께 논의하고 싶은 내용 (Open Questions) (Optional)**

- accessToken과 refreshToken 동시 만료 처리 시, 사용자 경험에 영향을 최소화하는 방법은?
- 회원 탈퇴 시 refresh_token 테이블 및 Redis 데이터를 즉시 정리할지, 일정 시간 유예할지?
- 다중 로그인 허용 여부 및 refreshToken 다중 발급 구조 고려 여부

# **용어 정의 (Glossary) (Optional)**

| 용어 | 설명 |
| --- | --- |
| accessToken | 사용자의 인증 정보를 담은 JWT, 서버 접근 시 쿠키로 포함됨 |
| refreshToken | accessToken 만료 시 재발급을 위한 토큰. DB에만 저장되며, 유효성 검증 시 DB에서 직접 조회함 |
| 블랙리스트 | 로그아웃 시 accessToken을 Redis에 등록하여 인증을 무효화하는 방식 |
| 하이브리드 인증 | 소셜 인증 후 자체 JWT 발급 방식 |
| Soft Delete | 회원 탈퇴 시 데이터를 삭제하지 않고 deleted_at을 채워 복구 가능하도록 설계한 방식 |