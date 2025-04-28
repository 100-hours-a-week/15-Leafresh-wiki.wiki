# **배경 (Background)**

- **프로젝트 목표:**
    
    환경 주제 기반 플랫폼에서 매주 반복되는 챌린지를 통해 사용자에게 실천 행동을 유도하고, 그에 따른 인증과 리워드 제공을 통해 서비스 지속성을 높인다.
    
- **문제 정의:**
    
    사용자들이 챌린지에 참여하는 방식이 명확하지 않거나 인증 기준이 불분명할 경우 이탈률이 높아질 수 있다. 또한 단체 챌린지와는 달리, 개인 챌린지는 정기성(요일, 시간)과 예시 이미지 제공이 핵심이므로 해당 메타 정보를 안정적으로 조회하고 안내하는 시스템 설계가 필요하다.
    
- **가설:**
    
    매주 요일 기준으로 인증 시간대와 리워드를 명확하게 제시하고, 예시 이미지를 제공하면 인증 품질이 향상되고 사용자 만족도 및 재참여율이 증가할 것이다.
    

# **목표가 아닌 것 (Non-goals) (Optional)**

- 개인 챌린지 인증에 대한 AI 자동 판별 기능은 본 도메인 범위에 포함되지 않음 (AI 연동은 별도 도메인에서 처리)
- 사용자의 인증 제출 로직은 별도 인증 도메인에서 관리하며, 본 도메인에서는 인증 제출 결과의 메타 정보만 제공함
- 사용자 맞춤형 챌린지 추천 로직은 향후 기능으로 고려하되, 본 구현 범위에 포함하지 않음

# **설계 및 기술 자료 (Architecture and Technical Documentation)**

## API 명세

### 개인 챌린지 목록 조회

- `GET /api/challenges/personal`
- **쿼리 파라미터**
    - `dayOfWeek: String` — 요일 필터링 (사용자의 클라이언트 기준, ex: `MONDAY`, `TUESDAY`, ...)
- **권한**
    - 인증 여부 무관 (익명 사용자도 조회 가능)
- **구현 상세**
    - **요청 예시**
        
        ```
        GET /api/challenges/personal?dayOfWeek=MONDAY
        ```
        
    - **비즈니스 로직**
        1. `dayOfWeek` 값이 존재하는 경우, 해당 요일에 해당하는 `personal_challenges` 목록만 조회한다.
            - DB 필터 조건: `WHERE day_of_week = :dayOfWeek`
        2. 인증 시작 시간(`verification_start_time`)과 종료 시간(`verification_end_time`), 인증 예시 이미지(example images)는 포함하지 않음.
        3. 각 챌린지에 대해 다음 정보를 응답: `id`, `title`, `description`, `imageUrl`, `leafReward`
        4. 챌린지 참여 이력은 포함되지 않음 (단순 메타 정보 조회)
    - **트랜잭션 처리:** 없음 (단순 Read)

### 개인 챌린지 상세 조회

- **API 명세**
    - `GET /api/challenges/personal/{challengeId}`
- **Path Variable**
    - `challengeId: Long` — 챌린지 ID
- **권한**
    - 인증 여부 무관 (익명 사용자도 조회 가능)
- **구현 상세**
    - **요청 예시**
        
        ```
        GET /api/challenges/personal/3
        ```
        
    - **비즈니스 로직**
        1. `challengeId`로 `personal_challenges` 테이블에서 챌린지 정보를 조회한다.
        2. 관련된 인증 예시 이미지 목록을 함께 조회한다.
            - 조인 대상: `personal_challenge_example_images`
            - 정렬: `ORDER BY sequence_number ASC`
        3. 예시 이미지는 `SUCCESS`, `FAILURE` type으로 나뉘며, 최대 10개까지 제공
        4. 인증 요일(`day_of_week`), 인증 가능 시간(`verification_start_time`, `verification_end_time`) 포함
        5. 사용자 인증 상태(status)는 로그인한 사용자일 경우 인증 도메인에서 가져와 응답에 추가
            - `status`: `NOT_SUBMITTED`, `PENDING_APPROVAL`, `SUCCESS`, `FAILURE` 중 하나

## 데이터베이스 스키마 (ERD)

![스크린샷 2025-04-27 오후 11.18.20.png](attachment:3ed2d1f8-fda5-47a7-b834-41c44a2d776d:스크린샷_2025-04-27_오후_11.18.20.png)

![스크린샷 2025-04-27 오후 11.18.26.png](attachment:c1849463-c220-46fa-ace5-45f153305214:스크린샷_2025-04-27_오후_11.18.26.png)

## **사용 기술 (Optional)**

- **Backend:** Java / Spring Boot 3.4.5
- **Database:** MySQL 8.0.41
- **Infrastructure:** AWS (EC2, RDS)

# **이외 고려사항들 (Other Considerations) (Optional)**

- **예시 이미지의 sequenceNumber는 front에 노출되는 순서와 동일하게 관리해야 하므로 sequence number를 명시적으로 저장**
- **요일(dayOfWeek)은 ENUM 처리 대신 VARCHAR(20)으로 설계함**
    
    → 이유: 테이블 확장성 및 다국어 지원 고려, enum 변경 시 마이그레이션 이슈 방지
    
- **사용자 인증 여부에 따라 챌린지 참여 상태(status) 필드 응답 포함 여부가 달라질 수 있음**

# **함께 논의하고 싶은 내용 (Open Questions) (Optional)**

# **용어 정의 (Glossary) (Optional)**

| 용어 | 정의 |
| --- | --- |
| leafReward | 챌린지 인증 성공 시 지급되는 포인트 단위 (Leafresh의 가상 화폐) |
| dayOfWeek | 인증 가능한 요일 (MONDAY ~ SUNDAY, 영문 대문자) |
| verificationStartTime, verificationEndTime | 인증 가능한 시간 범위 (String, "HH:mm" 포맷) |
| exampleImages.type | 인증 예시 유형: SUCCESS (성공 예시), FAILURE (실패 예시) |