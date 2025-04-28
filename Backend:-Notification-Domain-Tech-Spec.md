# **배경 (Background)**

- **프로젝트 목표 (Objective):** 사용자에게 챌린지 인증 결과나 주요 시스템 알림을 비동기적으로 전달함으로써 플랫폼 내 소통 효율성과 사용자 만족도를 향상시킨다.
    - **Key Result 1:** 알림 조회 응답 성공률 99% 이상 유지
    - **Key Result 2:** 알림 읽음 처리 응답 시간 평균 200ms 이내
    - **Key Result 3:** 알림 도달 후 읽음 처리 비율 70% 이상 유지
- **문제 정의 (Problem):**
    - 챌린지 인증 심사가 비동기로 진행되면서, 사용자에게 결과를 즉시 전달하기 위한 체계적인 알림 시스템이 필요함
    - 알림이 누락되거나 중복 표시될 경우 사용자 혼란 유발
    - 알림 목록의 빠른 조회 및 읽음 처리 효율이 낮으면 UX 저하 발생
- **가설 (Hypothesis):**
    
    사용자에게 AI 인증 결과나 주요 이벤트 정보를 알림으로 비동기 전달하고, 이를 빠르게 조회 및 읽음 처리 가능하도록 구성하면 사용자 체감 반응성과 리텐션이 증가할 것이다.
    

# **목표가 아닌 것 (Non-goals) (Optional)**

- 이메일, SMS 등의 외부 알림 연동은 이번 범위에 포함되지 않음
- 알림 수신 여부 개별 설정(구독 관리)은 추후 확장 범위로 고려

# **설계 및 기술 자료 (Architecture and Technical Documentation)**

## **API 명세**

### **알림 목록 조회 API**

- **API 명세**
    - `GET /api/members/notifications`
    - 커서 기반으로 로그인 사용자의 알림 목록 조회
- **권한**
    - 로그인한 사용자 (`IsAuthenticatedUser`)
- **구현 상세**
    - **요청**
        - 쿼리 파라미터: `cursorId` (옵션) – 마지막으로 받은 알림의 ID
        - 2주 이내 생성된 알림만 조회
    - **비즈니스 로직**
        1. 로그인 사용자 ID 추출
        2. 알림 테이블에서 `member_id = 현재 사용자` AND `created_at >= now() - 14일` 조건으로 필터링
        3. 커서 기반 페이징 적용:
            - `cursorId`가 있는 경우 `id < cursorId` 조건 추가
            - `ORDER BY id DESC` 기준으로 상위 10개 조회
        4. 응답 데이터 구성:
            - `id`, `title`, `content`, `createdAt`, `isRead`
            - 마지막 알림 ID를 `lastCursorId`로 포함
            - 다음 페이지 존재 여부를 `hasNext`로 반환

### **알림 읽음 처리 API**

- **API 명세**
    - `PATCH /api/members/notifications`
    - 현재 페이지에 노출된 알림들을 일괄 읽음 처리
- **권한**
    - 로그인한 사용자 (`IsAuthenticatedUser`)
- **구현 상세**
    - **비즈니스 로직**
        1. 로그인 사용자 ID 추출
        2. `notifications` 테이블에서 `member_id = 현재 사용자` AND `is_read = false`인 레코드들을 조회
        3. 조회된 모든 레코드의 `is_read = true`, `updated_at = now()`로 업데이트
            - **최적화**: Bulk Update 사용 (예: `WHERE member_id = ? AND is_read = false`)
        4. 상태 코드 204 No Content 반환

### 데이터베이스 스키마 (ERD)

![스크린샷 2025-04-28 오후 5.21.05.png](attachment:7ef8edb1-47ee-4c25-9209-32604cd18f37:스크린샷_2025-04-28_오후_5.21.05.png)

### 데이터 흐름 요약

- 알림 생성: 인증 이미지 심사 결과가 나오면, AI 백엔드 또는 백엔드 내부 스케줄러가 `notifications` 테이블에 알림 레코드 생성
- 알림 목록 조회: 사용자는 로그인 상태에서만 커서 기반으로 최근 알림을 페이징 조회 가능
- 알림 읽음 처리: 별도의 ID 없이 `PATCH` 요청 한 번으로 현재 계정의 읽지 않은 알림 일괄 처리

## **사용 기술 (Optional)**

- **Backend:** Java / Spring Boot 3.4.5
- **Database:** MySQL 8.0.41
- **Cache:** Redis 7.x (알림 비동기 전송을 위한 메시지 큐(Pub/Sub), 사용자별 알림 캐싱 구조 고려 가능)
- **Asynchronous Task Queue:** Spring @Async + Redis Pub/Sub
- **Infrastructure:** AWS (EC2, RDS)

# **이외 고려사항들 (Other Considerations) (Optional)**

- **성능 최적화**
    - 알림 목록은 커서 기반 페이지네이션 도입으로 대량 알림 데이터에 대한 조회 성능 확보
- **데이터 유효기간 관리**
    - 2주 이상 지난 알림은 조회 대상에서 제외하고, 일정 주기로 soft delete 후 정리
- **읽음 처리 UX**
    - 별도의 알림 ID 없이 현재 조회된 모든 알림을 일괄 읽음 처리하여 사용자 통신 비용 감소
- **트랜잭션 고려**
    - 읽음 처리 중 오류 발생 시 일괄 업데이트가 atomic하게 적용되도록 설계

# **함께 논의하고 싶은 내용 (Open Questions) (Optional)**

- 알림 유형(챌린지 승인, 리워드 지급 등)에 따라 필터 기능을 추가할 필요가 있을까?
- 알림 읽음 처리 시 ID 없이 일괄 처리하는 방식이 아닌, 프론트에서 전송한 ID 리스트 기반 처리 방식이 더 안전할까?

# **용어 정의 (Glossary) (Optional)**

| 용어 | 정의 |
| --- | --- |
| 알림 | 시스템 또는 AI가 사용자에게 전달하는 메시지로, 인증 결과, 리워드 지급, 주요 피드백 등을 포함 |
| isRead | 사용자가 알림을 확인했는지 여부를 나타내는 Boolean 값 |
| 커서 기반 페이지네이션 | 특정 ID를 기준으로 이후 데이터만 조회하는 방식으로, 무한 스크롤 UX 구현에 적합함 |