# **배경 (Background)**

- **프로젝트 목표:** 유저가 직접 챌린지를 생성하고 참여할 수 있는 커뮤니티 기반의 환경 실천 생태계를 구축한다.
    - **Key Result 1:** 유저가 생성한 단체 챌린지 수 100건 이상
    - **Key Result 2:** 인증 성공률 60% 이상 유지
    - **Key Result 3:** 챌린지를 통한 활동 참여자 수 1,000명 돌파
- **문제 정의 (Problem):**
    - 기존 개인 챌린지는 운영자가 고정된 과제를 부여하는 방식으로 유저의 주도적인 활동 유도가 어려웠음
    - 사용자가 자유롭게 챌린지를 만들고, 참여하고, 인증을 올릴 수 있는 구조 필요
    - 챌린지 성격(주제/시기/참여자 수 등)이 다양하므로 유연한 구조로 설계 필요

# **목표가 아닌 것 (Non-goals) (Optional)**

- **챌린지 결과에 따른 리워드 분배 정책 설계**는 이후 단계에서 처리

# **설계 및 기술 자료 (Architecture and Technical Documentation)**

## API 명세

### 이벤트 챌린지 목록 조회

- **API 명세**
    - **GET** `/api/challenges/events`
- **권한**
    - 비인증 사용자 포함 전체 사용 가능 (`PermitAll`)
- **구현 상세**
    1. `group_challenges` 테이블에서 다음 조건을 만족하는 레코드를 조회
        - `event_flag = TRUE`
        - `deleted_at IS NULL` (소프트 삭제 제외)
    2. 챌린지의 `id`, `title`, `description`, `image_url` 컬럼만 응답에 포함 (응답 속도 최적화 목적)
    3. 정렬은 기본적으로 생성일 내림차순 (`created_at DESC`)으로 적용
    4. 현재 참여 가능 여부(기간 조건 등)는 응답에 포함하지 않음 — 단순 목록 조회
- **쿼리 예시 (JPA 기준)**
    
    ```sql
    SELECT id, title, description, image_url
    FROM group_challenges
    WHERE event_flag = TRUE
      AND deleted_at IS NULL
    ORDER BY created_at DESC;
    ```
    
- **트랜잭션 처리**
    - 단순 조회이므로 트랜잭션 처리 불필요
- **주의 사항 및 고려점**
    - 추후 페이징이 필요할 경우 `cursorId` 또는 `created_at` 기반 커서 방식 도입 가능성 있음
    - 반환 필드는 확장성을 고려해 DTO로 분리하여 유지 (e.g., `EventChallengeListResponseDto`)

### 단체 챌린지 카테고리 목록 조회

- **API 명세**
    - `GET /api/challenges/group/categories`
- **권한**
    - 비인증 사용자 포함 전체 사용 가능 (`PermitAll`)
- **구현 상세**
    - `group_challenge_categories` 테이블에서 `activated = TRUE`인 레코드만 조회
    - `sequence_number` 오름차순으로 정렬하여 UI에서 설정한 카테고리 순서 유지
    - 각 카테고리의 `name` 값을 `category` 필드로, 사용자 친화적인 표현은 별도로 설정한 label(`label`)로 매핑하여 반환
    - 함께 제공할 이미지 URL은 `image_url` 컬럼의 값을 그대로 사용
    - 응답 필드 구조는 다음과 같은 키로 구성됨: `category`, `label`, `imageUrl`
- **예외 처리**
    - 만약 조회된 카테고리가 하나도 없을 경우, 빈 배열(`[]`)을 반환 (에러 아님)
- **트랜잭션 처리**
    - 단순 조회이므로 트랜잭션 처리 불필요
- **보안 고려사항:**
    - 인증/인가 없이 접근 가능하므로, 캐싱 정책 설정 가능
    - 응답 필드는 사전에 정의된 label 목록으로 한정되어 있어 정보 노출 이슈 없음
- **성능 최적화:**
    - `activated`, `sequence_number` 컬럼에 인덱스 설정 추천
    - 정적 데이터이므로 Redis나 CDN 캐싱 고려 가능 (데이터 변동이 매우 드문 경우)

### 단체 챌린지 목록 조회

- **API 명세**
    - `GET /api/challenges/group`
- **권한**
    - 비인증 사용자 포함 전체 사용 가능 (`PermitAll`)
    - 단, 참여 상태나 인증 이력 등 개인화된 정보는 미포함됨
- **요청 (Query Parameters)**
    
    
    | 이름 | 타입 | 설명 | 필수 여부 |
    | --- | --- | --- | --- |
    | `input` | String | 검색 키워드 (제목/설명에 포함된 단어) | 선택 |
    | `category` | String | 카테고리 필터 (e.g., `ZERO_WASTE`) | 선택 |
    | `cursorId` | Long | 커서 기반 페이지네이션을 위한 ID | 선택 |

예시: `GET /api/challenges/group?input=텀블러&category=ZERO_WASTE&cursorId=123`

- **구현 상세**
    1. **쿼리 파라미터 검증**
        - `input`: 길이 제한 (예: 50자 이하)
        - `category`: ENUM 타입 필터링
        - `cursorId`: 양의 정수인지 확인
    2. **검색 조건 구성**
        - `input`이 존재하면, `title`, `description` 컬럼에 대해 `LIKE %input%` 검색
        - `category`가 존재하면, 일치하는 카테고리 조건 추가
        - `cursorId`가 존재하면, `id < cursorId` 조건 추가 (기본 정렬: `id DESC`)
        - 페이지 크기는 기본 10개, 하드코딩 또는 config 관리
    3. **쿼리 예시 (JPA/QueryDSL 기준)**
        
        ```java
        SELECT *
        FROM group_challenges
        WHERE status = 'ACTIVE'
          AND (:input IS NULL OR (title LIKE %:input% OR description LIKE %:input%))
          AND (:category IS NULL OR category = :category)
          AND (:cursorId IS NULL OR id < :cursorId)
        ORDER BY id DESC
        LIMIT 10;
        ```
        
    4. **참여자 수 포함 처리**
        - 각 챌린지 ID에 대해 `group_challenge_participant_records` 테이블에서 count 조회
        - N+1 방지 위해 서브쿼리 또는 JOIN + GROUP BY 활용 (예: `Map<Long, Integer> challengeIdToCount`)
    5. **응답 가공**
        - `hasNext`: 결과가 10개일 경우 true
        - `lastCursorId`: 결과 목록의 마지막 챌린지 ID
- **트랜잭션 처리**
    - 트랜잭션 사용하지 않음 (단순 조회)
- **예상 성능 고려사항**
    - 참여자 수는 JOIN 사용 시 DB 성능 이슈 대비 필요 (서브쿼리 캐싱 or Redis 캐싱 가능)

### 단체 챌린지 상세 조회

- **API 명세**
    - `GET /api/challenges/group/{challengeId}`
- **권한**
    - 비인증 사용자 포함 전체 사용 가능 (`PermitAll`)
    - 단, 인증 이미지 및 유저 인증 상태는 로그인 시에만 포함됨
- **요청 (Path Variable)**
    
    
    | 이름 | 타입 | 설명 |
    | --- | --- | --- |
    | `challengeId` | Long | 단체 챌린지 ID (PK) |
- **구현 상세 (Processing Flow)**
    1. **챌린지 기본 정보 조회**
        - `challengeId`를 기준으로 `group_challenges` 테이블에서 챌린지 정보를 조회
        - `deleted_at IS NULL` 조건 필수
        - 포함 컬럼: `title`, `description`, `startDate`, `endDate`, `verificationStartTime`, `verificationEndTime`, `leafReward`, `thumbnailUrl`, `maxParticipantCount`
    2. **인증 예시 이미지 조회**
        - `group_challenge_example_images` 테이블에서 `challenge_id`로 필터링
        - 정렬 기준: `sequenceNumber ASC`
        - 반환 필드: `id`, `imageUrl`, `type`, `description`, `sequenceNumber`
    3. **유저 인증 이미지 조회**
        - `group_challenge_verification_images` 테이블에서 최대 9개 이미지 URL 조회
    4. **유저 인증 상태 조회 (로그인 시에만)**
        - `group_challenge_verifications`에서 가장 최근 인증 제출의 `status` 필드 사용
        - 상태 값 ENUM: `NOT_SUBMITTED`, `PENDING_APPROVAL`, `APPROVED`, `REJECTED`
    5. **응답 객체 조립**
        - 기본 정보 + 예시 이미지 + 유저 인증 이미지 + 인증 상태 포함
        - 인증 상태는 로그인 시에만 포함
- **트랜잭션 처리**
    - 해당 API는 모두 조회 로직이므로 **트랜잭션 미사용**

### 단체 챌린지 생성

- **API 명세**
    - `POST /api/challenges/group`
- **권한**
    - 로그인한 사용자 (`IsAuthenticatedUser`)
- **구현 상세 (Processing Flow)**
    1. **요청 데이터 유효성 검증**
        - `title`, `description`, `category`, `startDate`, `endDate`, `verificationStartTime`, `verificationEndTime`, `exampleImages` 등 필수 항목 누락 여부 확인
        - 날짜 형식 검증 (`YYYY-MM-DD`, `HH:mm`)
        - `startDate`는 현재 시점보다 미래일 것
        - `endDate`는 `startDate` 이후일 것
        - `verificationEndTime` > `verificationStartTime`일 것
        - `exampleImages`의 최대 개수는 10개로 제한, `sequenceNumber` 중복 불가
        - `category` 값은 ENUM: `ZERO_WASTE`, `PLOGGING`, `ENERGY_SAVING`, ... 중 하나
        - AI 생성 가능 여부 사전 확인 API를 호출해 중복 여부 확인 (선택적)
    2. **DB 저장 순서 및 로직**
        1. `group_challenges` 테이블에 챌린지 메타데이터 저장
            - `creator_id`: 현재 로그인한 사용자 ID
            - `status`: 초기값 `ACTIVE`
            - `created_at`, `updated_at`: 현재 시간
        2. 챌린지 저장 성공 시, `exampleImages` 배열을 순회하며
            - `group_challenge_example_images` 테이블에 각 이미지 레코드 삽입
            - `type`, `description`, `sequence_number` 등을 함께 저장
    3. **S3 이미지 처리**
        - 프론트엔드에서 presigned URL을 통해 업로드한 이미지의 URL을 그대로 수신
        - 이미지 유효성은 사전 presigned 요청 단계에서 확인됨
- **트랜잭션 처리**
    - `@Transactional` 범위: `group_challenges` + `group_challenge_example_images`
    - 챌린지 정보 또는 예시 이미지 저장 중 하나라도 실패 시 전체 롤백
    - 예외 상황 (예: `sequenceNumber` 중복, 날짜 오류, 필드 누락)은 커스텀 예외로 처리하여 400 Bad Request 반환

### 단체 챌린지 생성 가능 여부 확인

- **API 명세**
    - `POST /api/challenges/group/validation`
- **권한**
    - 로그인한 사용자 (`IsAuthenticatedUser`)
- **요청 (Request Body)**
    
    
    | 필드명 | 타입 | 설명 |
    | --- | --- | --- |
    | `memberId` | Long | 챌린지를 생성하려는 사용자 ID |
    | `challengeName` | String | 생성 요청 챌린지 제목 |
    | `startDate` | String | 챌린지 시작일 (`YYYY-MM-DD`) |
    | `endDate` | String | 챌린지 종료일 (`YYYY-MM-DD`) |
    | `challenge` | Array | 기존 챌린지 목록. AI가 유사도 비교에 사용할 데이터 |
- **구현 상세**
    - AI 서버에서 담당하므로 기재 X

### 단체 챌린지 수정

- **API 명세**
    - PATCH `/api/challenges/group/{challengeId}`
    - API 문서 링크: [API Docs 링크 - 단체 챌린지 수정] (예시)
- **권한**
    - 로그인한 사용자 (IsAuthenticatedUser) 중 챌린지 생성자 본인만 가능
    - 관리자 권한 (`IsAdminUser`): 모든 챌린지 삭제 가능
- **요청 (Request Body)**
    - 챌린지 기본 정보 + 예시 이미지 정보 통합 수정
    - 필수 및 선택 항목 구분
- **구현 상세**
    1. 유효성 검증
        - `challengeId`로 존재하는 챌린지인지 확인하고, 삭제 상태가 아닌지 검증
        - 로그인한 유저가 해당 챌린지의 생성자인지 확인 (작성자 권한 체크)
        - 관리자 계정은 예외적으로 모든 챌린지 삭제 가능
        - 날짜/시간/카테고리/참여 인원 등 값의 형식, 범위 검증
        - 인증 시간: `verificationStartTime` ≤ `verificationEndTime` 조건 확인
    2. 챌린지 기본 정보 수정
        - `group_challenges` 테이블에 대해 다음 필드 수정
            - 제목(`title`)
            - 설명(`description`)
            - 카테고리(`category`)
            - 썸네일(`thumbnailImageUrl`)
            - 시작일/종료일
            - 인증 가능 시간(`verificationStartTime`, `verificationEndTime`)
            - 최대 참여 인원(`maxParticipantCount`)
        
        ```sql
        UPDATE group_challenges
        SET title = ?, description = ?, category = ?, ...
        WHERE id = :challengeId
        ```
        
    3. 예시 이미지 처리 (복합 작업)
        - `exampleImages.keep`: 기존 이미지의 `sequenceNumber`만 업데이트
            
            ```sql
            UPDATE group_challenge_example_images
            SET sequence_number = ?
            WHERE id = ? AND challenge_id = :challengeId
            ```
            
        - `exampleImages.new`: 신규 이미지 생성
            - FK: `challenge_id`
            - 필드: `image_url`, `type`, `description`, `sequence_number`
        - `exampleImages.deleted`: 지정된 이미지 ID들 삭제 처리
            - soft delete
- **트랜잭션 처리**
    - 기본 정보 수정 + 이미지 `순서 변경`, `추가`, `삭제`는 **동시에 처리되어야 함**
    - 트랜잭션 범위 내에서 오류 발생 시 전체 롤백

### 단체 챌린지 삭제

- **API 명세**
    - `DELETE /api/challenges/group/{challengeId}`
    - API 문서 링크: [API Docs 링크 - 단체 챌린지 삭제] (예시)
- **권한**
    - 로그인한 사용자 (`IsAuthenticatedUser`): 자신이 생성한 챌린지만 삭제 가능
    - 관리자 권한 (`IsAdminUser`): 모든 챌린지 삭제 가능
- **요청 (Path Variable):**
    - `challengeId: Long` – 삭제할 단체 챌린지 ID
- **구현 상세**
    1. 챌린지 존재 여부 확인
        - `challengeId`로 `group_challenges` 테이블에서 챌린지 조회
        - `deleted_at IS NULL` 조건 만족해야 함
        - 존재하지 않거나 이미 삭제된 챌린지일 경우 404 Not Found 반환
    2. 삭제 권한 검증
        - 요청자의 `memberId`가 챌린지의 `creator_id`와 일치해야 함
        - 불일치 시 403 Forbidden 반환
        - 관리자 계정은 예외적으로 모든 챌린지 삭제 가능
    3. Soft Delete 처리
        - `group_challenges` 테이블의 `deleted_at` 컬럼에 현재 시간 설정
        - 실제 레코드는 삭제하지 않음
    4. 데이터 연관성 유지
        - `~~group_challenge_participant_records`, `group_challenge_verifications` 등 관련 테이블의 데이터는 삭제하지 않음~~ 참여자가 없는 경우에만 단체 챌린지 삭제 가능
        - 단, 이후 목록 조회 시 `deleted_at IS NULL` 조건을 기본으로 추가해야 함
- **트랜잭션 처리**
    - 단일 row update이므로 별도의 트랜잭션 범위 필요 없음
    - 단, 추후 복수 작업 연동 시 `@Transactional` 적용 가능

## 데이터베이스 스키마 (ERD)

![스크린샷 2025-04-27 오후 11.31.32.png](attachment:3e9829a5-1677-41ee-8d71-02b0206c4ceb:스크린샷_2025-04-27_오후_11.31.32.png)

![스크린샷 2025-04-27 오후 11.31.38.png](attachment:9458f05c-c4b1-4b92-8acf-9771e0760439:스크린샷_2025-04-27_오후_11.31.38.png)

![스크린샷 2025-04-27 오후 11.31.46.png](attachment:af9b82e5-1102-4d2b-86bf-c6dbf58e08d7:스크린샷_2025-04-27_오후_11.31.46.png)

## **사용 기술 (Optional)**

- **Backend:** Java 21 / Spring Boot 3.4.5
- **Database:** MySQL 8.0.41
- **Infrastructure:** AWS (EC2, RDS, S3)
- **AI 연동:** 내부 Python FastAPI 서비스와 통신 (gRPC 또는 HTTP)

# **이외 고려사항들 (Other Considerations) (Optional)**

- 인증 제출 후 AI 검토에 시간이 걸릴 수 있으므로 비동기 처리 구조 필요
- 커서 기반 페이징으로 인기 챌린지/신규 챌린지 정렬 대응
- 챌린지 예시 이미지 S3 업로드 및 정렬 UI/UX 일관성 확보 필요

# **함께 논의하고 싶은 내용 (Open Questions) (Optional)**

- 인증 실패 시 재도전 기회는 몇 회까지 허용할 것인가?
- 챌린지 삭제 후 기존 인증 데이터 보존 여부에 대한 정책 설정

# **용어 정의 (Glossary) (Optional)**

| 용어 | 설명 |
| --- | --- |
| 단체 챌린지 (Group Challenge) | 유저 또는 운영자가 생성할 수 있는 공동 참여형 환경 실천 활동 |
| 인증 예시 이미지 | 챌린지의 의도된 인증 기준을 보여주기 위한 성공/실패 샘플 이미지 |
| 인증 가능 시간 | 챌린지 요일별 인증을 허용하는 시간대 (`00:00 ~ 23:59`) |
| AI 판정 | 유저가 업로드한 이미지가 챌린지 기준을 충족하는지 AI 판단 |