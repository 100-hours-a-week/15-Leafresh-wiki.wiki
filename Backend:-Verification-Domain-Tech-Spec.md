# **배경 (Background)**

- **프로젝트 목표 (Objective):** 사용자에게 직관적이고 간편한 인증 경험을 제공하여 챌린지 참여율과 성공률을 높이고, 인증 시스템의 정확성과 운영 효율을 향상시킨다.
    - **핵심 결과 (Key Result) 1:** 챌린지 인증 성공률 20% 향상 (현재 대비)
    - **핵심 결과 (Key Result) 2:** 인증 관련 사용자 문의(CS) 30% 감소
    - **핵심 결과 (Key Result) 3:** 인증 후 AI 판별 완료까지 평균 응답 시간 5초 이내로 단축
- **문제 정의 (Problem):**
    - 인증 가능 시간대를 벗어난 인증 시도, 요일 조건 미충족 등으로 인해 인증 실패율이 높음
    - 성공/실패 인증 예시 부족으로 사용자 혼란이 잦음
    - AI 판별 결과가 지연되며, 사용자에게 불확실한 상태가 지속됨
    - 인증 조건을 확인하기 어려워 시도 자체를 포기하는 사용자도 존재함
- **가설 (Hypothesis):** 인증 조건을 사전 노출하고, 인증 후 자동으로 AI가 결과를 판별하여 비동기적으로 전달되도록 하면 인증 성공률과 사용자 만족도가 높아질 것이다.

# **목표가 아닌 것 (Non-goals) (Optional)**

- 챌린지 미참여 상태에서 인증 시도 시 강제 참여 처리
- 인증 결과에 따른 자동 포인트 지급 로직 (별도 도메인)
- 관리자용 인증 내역 관리 기능

# **설계 및 기술 자료 (Architecture and Technical Documentation)**

## API 명세

### 개인 챌린지 인증 규약 조회

- **API 명세**
    - `GET /api/challenges/group/{challengeId}/rules`
- **권한**
    - 모든 사용자 (비로그인 상태 포함)
- **요청 (Request Path Variable)**
    - `challengeId`: Long (조회할 개인 챌린지 ID)
- **구현 상세**
    - **처리 로직**
        1. `{challengeId}`로 개인 챌린지 존재 여부 검증
            - 존재하지 않을 경우 `404 Not Found` 반환
        2. `personal_challenges` 테이블에서 해당 챌린지의 요일 및 시간 조건 조회
            - 인증 가능한 요일(`day_of_week`), 시작 시간(`start_time`), 종료 시간(`end_time`)
        3. `personal_challenge_example_images` 테이블에서 해당 챌린지 ID에 매핑된 인증 예시 이미지 목록 조회
            - `type`: `SUCCESS`, `FAILURE` 값 중 하나
            - `sequence_number`를 기준으로 정렬하여 반환
        4. 위 두 데이터를 조합하여 인증 규약 정보(`certificationPeriod`, `exampleImages`)로 구성된 응답 반환
    - **트랜잭션 관리**
        - 단순 조회 API이므로 트랜잭션은 불필요
        - 단, 인증 조건/예시 이미지가 다른 테이블에 분산되어 있으므로 **일관된 읽기(Read Consistency)**를 보장하도록 DB Isolation Level은 `READ COMMITTED` 이상 유지 권장

### 개인 챌린지 인증 생성 (제출)

- **API 명세**
    - `POST /api/challenges/personal/{challengeId}/verifications`
- **권한**
    - 로그인한 사용자 (IsAuthenticatedUser)
- **요청 (Request Path Variable)**
    - `challengeId`: Long — 인증할 개인 챌린지 ID
- **요청 (Request Body)**
    
    ```json
    {
        "imageUrl": "string",
        "content": "string"
    }
    ```
    
- **구현 상세**
    - **요청 데이터 유효성 검증**
        1. `imageUrl`, `content` 필수 항목 검사 (null, 빈 문자열 허용하지 않음)
        2. 이미지 URL 형식이 적절한지 (`http/https`, S3 형식 등)
    - **기초 정보 조회 및 검증**
        1. `{challengeId}`로 개인 챌린지 존재 여부 검증
            - 없으면 `404 Not Found` 반환
        2. 해당 사용자의 당일 인증 여부 확인
            - 이미 인증 기록이 있으면 `400 Bad Request ("오늘은 이미 인증을 완료했습니다.")`
        3. 챌린지 인증 가능 요일/시간 검증
            - 요일(`day_of_week`)과 현재 요일이 일치하는지
            - 현재 시간이 `start_time` ~ `end_time` 범위 내에 있는지
            - 위 조건을 만족하지 않으면 `400 Bad Request ("인증 가능한 시간이 아닙니다.")`
    - **DB 처리 로직**
        1. 인증 이미지 및 내용 저장 (`personal_challenge_verifications` 테이블)
            - 저장 필드: `member_id`, `challenge_id`, `image_url`, `content`, `submitted_at`
        2. 이후 AI 이미지 인증 서버로 전송 준비
    - **트랜잭션 관리**
        - 인증 중복 확인 → 저장은 일관성 보장을 위해 트랜잭션 처리 필요
        - 인증 저장 도중 실패 시 롤백
        - `READ COMMITTED` 이상 권장
    - **에러 상황 정의**
        - 인증 제출 불가 조건
            - `이미 인증 완료`: 해당 일자에 인증 기록 존재
            - `인증 가능 요일이 아님`: 요일 미일치
            - `인증 가능 시간이 아님`: 시간 범위 외 요청
            - `인증 내용 누락`: content가 null or 빈 문자열
            - `이미지 누락`: imageUrl이 null or 빈 문자열
            - `이미지 형식 오류`: 서버에서 URL이 S3 업로드 형식이 아닌 경우
            - `현재 인증 불가 상태`: 시스템 점검, 챌린지 종료 등
    - **보안 및 검증**
        - memberId는 JWT 토큰 기반 파싱
        - content 필드는 XSS 필터링 필요
        - imageUrl은 유효한 도메인만 허용되도록 화이트리스트 기반 검증
    - **예외 처리 가이드**
        - 인증 실패 사유에 따라 세부 메시지 분기 처리하여 사용자 피드백 향상

### 단체 챌린지 인증 규약 조회

- **API 명세**
    - `GET /api/challenges/group/{challengeId}/rules`
- **권한**
    - 모든 사용자 (비로그인 상태 포함)
- **요청 (Request Path Variable)**
    - `challengeId`: Long — 조회할 단체 챌린지 ID
- **구현 상세**
    - **처리 로직**
        1. `{challengeId}`로 단체 챌린지 존재 여부 검증
            - 존재하지 않을 경우 `404 Not Found` 반환
        2. `group_challenges` 테이블에서 해당 챌린지의 인증 가능 기간 정보 조회
            - 시작일(`start_date`), 종료일(`end_date`)
            - 인증 가능 시간(`start_time`, `end_time`)
        3. `group_challenge_example_images` 테이블에서 해당 챌린지 ID에 매핑된 인증 예시 이미지 목록 조회
            - 각 예시에는 `image_url`, `description`, `sequence_number`, `type(SUCCESS/FAILURE)` 포함
            - `sequence_number ASC` 기준으로 정렬하여 응답
        4. 위 두 데이터를 조합하여 응답 형태로 구성
            - `certificationPeriod`: `{ startDate, endDate, startTime, endTime }`
            - `exampleImages`: 예시 이미지 목록 배열
    - **트랜잭션 관리**
        - 단순 조회 API이므로 트랜잭션은 필요하지 않음
        - 다만, 인증 기간 정보와 예시 이미지가 분리된 테이블에 존재하므로 **일관된 읽기(Read Consistency)** 보장을 위해 `READ COMMITTED` 수준 유지 권장

### 단체 챌린지 참여 이력 생성

- **API 명세**
    - `POST /api/challenges/group/{challengeId}/participations`
- **권한**
    - 로그인한 사용자 (IsAuthenticatedUser)
- **요청 (Request Path Variable)**
    - `challengeId`: Long — 참여할 단체 챌린지 ID
- **구현 상세**
    - **처리 로직**
        1. `{challengeId}`로 단체 챌린지 존재 여부 확인
            - 없을 경우 `404 Not Found` 응답 반환
        2. 현재 로그인된 사용자(`memberId`) 기준으로
            
            `group_challenge_participant_records` 테이블에
            
            해당 `challengeId`에 대한 참여 이력이 이미 존재하는지 확인
            
            - 존재하면 `400 Bad Request` 반환
        3. 해당 단체 챌린지에 대한 참여 조건 검사
            - 모집 기간이 지난 챌린지인 경우 `403 Forbidden`
            - 인증 자격 제한이 있을 경우(예: 관리자 승인 필요 등) 권한 검증
        4. 유효한 챌린지 참여 요청이면
            
            `group_challenge_participant_records` 테이블에 새로운 참여 레코드 생성
            
            - 상태(`status`)는 기본적으로 `ACTIVE`
            - 참여 시각(`joined_at`)은 현재 시각
        5. 생성된 레코드의 ID와 상태, 시간 정보를 포함해 `201 Created` 응답 반환
    - **트랜잭션 관리**
        - 참여 기록 생성은 단일 테이블 insert이지만, **중복 참여 확인 → 생성**까지 일관성을 유지해야 하므로
            
            트랜잭션 처리 필요
            
        - `READ COMMITTED` 또는 `SERIALIZABLE` 수준에서
            
            **중복 참여 race condition** 방어 필요
            
    - **동시성 제어**
        - 동일한 사용자가 동시에 요청할 수 있으므로 DB level에서 `challenge_id + member_id`에 유니크 인덱스 필수 또는 `SELECT FOR UPDATE`를 사용해 중복 생성 방지
    - **성능 고려사항**
        - `group_challenge_participant_records.challenge_id`와 `member_id`에 복합 인덱스 권장
    - **보안 및 검증**
        - `memberId`는 JWT 또는 세션 기반 인증에서 파싱한 값 사용
        - 챌린지의 상태(`IN_PROGRESS`, `ENDED`, `NOT_STARTED`) 등에 따라
            
            참여 가능 여부를 판단
            

### 단체 챌린지 인증 생성 (제출)

- **API 명세**
    - `POST /api/challenges/group/{challengeId}/verifications`
- **권한**
    - 로그인한 사용자 (IsAuthenticatedUser)
- **요청 (Request Path Variable)**
    - `challengeId`: Long — 인증 대상 단체 챌린지 ID
- **요청 (Request Body)**
    
    ```json
    {
        "imageUrl": "string",
        "content": "string"
    }
    ```
    
- **구현 상세**
    - **요청 데이터 유효성 검증**
        1. `imageUrl`, `content` 필수 여부 검증
        2. `imageUrl`이 업로드된 유효한 형식인지 확인 (예: 사전 정의된 S3 버킷 형식)
        3. `content`는 HTML/스크립트 포함 금지 (XSS 방지 처리)
    - **챌린지 및 참여 기록 확인**
        1. `{challengeId}`로 단체 챌린지 존재 여부 확인
            - 존재하지 않으면 `404 Not Found`
        2. 현재 사용자가 해당 챌린지에 참여 중인지 확인 (`group_challenge_participant_records`)
            - 없으면 `403 Forbidden`
        3. 당일 인증 제출 여부 확인
            - 이미 인증했으면 `400 Bad Request ("오늘은 이미 인증을 완료했습니다.")`
    - **인증 가능 조건 확인**
        1. 인증 제출 날짜가 챌린지의 `startDate ~ endDate` 범위 내인지 검증
        2. 인증 가능 시간(`startTime ~ endTime`) 범위 내인지 검증
        3. 인증 가능 기간/시간이 아니라면 `400 Bad Request ("인증 가능한 시간이 아닙니다.")`
    - **DB 저장 처리**
        1. `group_challenge_verifications` 테이블에 인증 정보 저장
            - 저장 필드: `participant_id`, `challenge_id`, `image_url`, `content`, `submitted_at`, `ai_status: PENDING`
        2. 저장 후, AI 인증 서버로 전송 준비
    - **트랜잭션 처리**
        - 참여 기록 조회 → 인증 중복 확인 → 인증 데이터 저장까지 단일 트랜잭션으로 처리
        - 예외 발생 시 롤백
        - ~~MQ 전송은 트랜잭션 밖에서 수행하되, 저장 성공 후 후속 동작으로 처리~~ MQ에 저장은 AI 서버에서 수행
    - **AI 인증 연동 흐름 (선택 기능)**
        - ~~인증 저장 직후 AI 인증 요청 메시지를 MQ(Kafka/RabbitMQ/Redis PubSub 등)를 통해 전송~~
        - 메시지에는 `challengeId`, `memberId`, `imageUrl`, `verificationId` 포함
        - 추후 AI 결과 수신 시 해당 인증의 `status`, `verified_at` 등 업데이트

### AI 서버로 사진 인증 요청 (BE → AI)

- **API 명세**
    - `POST /ai/image/verification`
- **권한**
    - 내부 백엔드 시스템에서 호출 (인증된 서버 간 통신만 허용, 내부 전용 토큰 또는 네트워크 제한 권장)
- **요청 (Request Body)**
    
    ```json
    {
        "imageUrl": "string",
        "memberId": 1,
        "challengeId": 1,
        "date": "2025-04-14",
        "challengeName": "string"
    }
    ```
    
- **구현 상세**
    - **요청 데이터 유효성 검증**
        1. `imageUrl`: null 또는 빈 문자열 불가, URL 형식 확인
        2. `memberId`, `challengeId`: null 불가, 0보다 큰 정수
        3. `date`: yyyy-MM-dd 형식의 문자열, 파싱 가능해야 함
        4. `challengeName`: null 또는 빈 문자열 불가
        5. 이미지 용량 제한 있을 경우, 프론트에서 사전 체크하거나 Content-Length 기반 검증 필요
    - **처리 로직**
        1. 위 필수 항목들이 모두 유효하면, AI 서버는 해당 정보를 MQ에 발행 (MQ 연동은 AI 서버의 책임)
        2. BE는 인증 결과를 기다리지 않으며, 요청이 정상적으로 전달되었음을 의미하는 `202 Accepted` 응답만 반환받음
        3. 이후 인증 결과는 AI 서버가 별도 결과 수신 API로 전송 (`POST /api/challenges/{challengeId}/image/verification/result`)
    - **응답 처리**
        - 정상 접수되었을 경우: `202 Accepted`
        - 필수 항목 누락/유효하지 않은 경우: `400 Bad Request`
- **트랜잭션 및 책임 분리**
    - 이 API는 인증 처리 결과를 저장하거나 판단하지 않음
    - 요청은 AI 서버에 위임하며, 실제 인증 로직 및 MQ 발행은 AI 서버 책임
    - 따라서 DB 트랜잭션은 발생하지 않으며, 단순한 요청 전달만 담당

### AI 서버가 인증 결과 전송 (AI → BE)

- **API 명세**
    - `POST /api/challenges/{challengeId}/image/verification/result`
- **권한**
    - AI 서버 전용 내부 호출 (인증 토큰 or 허용 IP 기반 인증 적용 권장)
- **요청 (Request Body)**
    
    ```json
    {
        "memberId": 1,
        "challengeId": 1,
        "date": "2025-04-14",
        "result": true
    }
    ```
    
- **구현 상세**
    - **요청 데이터 유효성 검증**
        1. `memberId`: 필수, 정수, 존재하는 사용자 ID여야 함
        2. `challengeId`: path variable, 필수, 정수, 존재하는 챌린지 ID여야 함
        3. `date`: 필수, `yyyy-MM-dd` 포맷의 문자열, 인증 제출 일자
        4. `result`: 필수, boolean (`true`=인증 성공, `false`=실패)
    - **처리 로직**
        1. `challengeId`와 `memberId`로 해당 유저의 인증 기록 조회
            - 인증 제출 기록(`verifications` 등)에 해당 날짜(`date`) 인증이 존재해야 함
            - 존재하지 않으면 404 반환
        2. 해당 인증 기록에 대해 `result` 값을 저장
            - `SUCCESS` or `FAILURE`로 상태 갱신
            - `verified_at`에 현재 시각 저장
        3. 인증 상태 변경이 성공하면 200 OK 반환
- **트랜잭션 관리**
    - 인증 결과 저장 로직은 단일 엔티티에 대한 update이므로, 단일 트랜잭션으로 처리
    - 업데이트 실패 시 전체 롤백
- **BE 책임 범위 요약**
    - 인증 기록이 있는지 검증
    - 인증 성공/실패 여부를 기록
    - 인증 상태 변경 후 결과 저장

### 개인 챌린지 인증 결과 조회 (FE → BE)

- **API 명세**
    - `GET /api/challenges/personal/{challengeId}/verification/result`
- **권한**
    - 로그인한 사용자 (IsAuthenticatedUser)
- **구현 상세**
    - **요청 Path Variable**
        - `challengeId`: Long (조회할 개인 챌린지 ID)
    - **처리 로직**
        1. 인증된 사용자 기준으로 해당 챌린지 참여 여부 검증
            - 참여하지 않은 챌린지에 대해 요청한 경우 403 Forbidden 반환
        2. `challengeId`와 `memberId`를 기준으로 인증 결과 테이블(`personal_challenge_verifications` 등)에서 오늘 날짜에 대한 인증 결과 존재 여부 조회
        3. 인증 결과가 **이미 도착한 경우**
            - `result`: true 또는 false를 포함한 응답 반환 (200 OK)
        4. 인증 결과가 **아직 도착하지 않은 경우**
            - 상태 값이 null인 경우 → 202 Accepted 반환 (처리 중 상태)
        5. 챌린지가 존재하지 않을 경우 → 404 Not Found 반환
- **트랜잭션 관리**
    - 단순 조회 API로 트랜잭션 불필요
    - 일관된 읽기를 위해 READ COMMITTED 이상 권장
- **예상 사용 시나리오**
    - 사용자가 인증 제출 후, 프론트에서 일정 주기로 이 API를 호출하여 AI 결과 도착 여부 확인
    - 응답이 `202`이면 폴링 계속, `200`이면 결과 화면 전환

### 단체 챌린지 인증 결과 조회 (FE → BE)

- **API 명세**
    - `GET /api/challenges/group/{challengeId}/verification/result`
- **권한**
    - 로그인한 사용자 (IsAuthenticatedUser)
- **구현 상세**
    - **요청 Path Variable**
        - `challengeId`: Long (조회할 단체 챌린지 ID)
    - **처리 로직**
        1. 인증된 사용자 기준으로 해당 단체 챌린지 참여 여부 검증
            - 참여 기록이 없는 경우 `403 Forbidden` 반환
            - `group_challenge_participant_records`로 참여 여부 확인
        2. 오늘 날짜 기준으로 인증 제출 이력이 존재하는지 확인
            - 존재하지 않는 경우 `404 Not Found` 또는 202 반환 (비즈니스 선택)
        3. `group_challenge_verifications` 테이블에서 `challengeId`, `memberId`, `date=오늘` 기준으로 인증 결과 조회
        4. 인증 결과가 **도착한 경우**
            - `result`: true 또는 false 포함한 응답 반환 (`200 OK`)
        5. 인증 결과가 **아직 도착하지 않은 경우**
            - `result` 필드가 null이면 `202 Accepted` 반환 (처리 중 상태)
        6. 챌린지가 존재하지 않는 경우 `404 Not Found` 반환
- **트랜잭션 관리**
    - 단순 조회 API이므로 트랜잭션 불필요
    - 단일 일자 조건으로 필터링하므로 적절한 인덱스(`member_id`, `challenge_id`, `submitted_at`) 필요
    - 일관된 읽기를 위해 READ COMMITTED 이상 권장
- **예상 사용 시나리오**
    - 사용자가 인증 제출 후, 프론트에서 일정 주기로 이 API를 호출하여 AI 인증 결과 도착 여부 확인
    - 응답이 `202`이면 계속 polling, `200`이면 결과 안내 화면으로 전환

### 특정 단체 챌린지 인증 내역 목록 조회

- **API 명세**
    - `GET /api/challenges/group/{challengeId}/verifications`
    - 쿼리 파라미터: `cursorId` (선택) - 이전 응답의 마지막 인증 ID로, 이후 데이터를 조회할 때 사용
- **권한**
    - 로그인한 사용자 (IsAuthenticatedUser)
- **구현 상세**
    - **요청 Path Variable**
        - `challengeId`: Long (단체 챌린지 ID)
    - **요청 Query Parameter**
        - `cursorId`: Long (선택)
            
            이전 요청에서 받은 마지막 인증 ID. 이후 페이지의 인증 내역을 조회할 때 사용되는 커서 기반 페이지네이션 값
            
    - **처리 로직**
        1. `{challengeId}`에 해당하는 단체 챌린지가 존재하는지 검증
            - 없을 경우 404 Not Found 반환
        2. 로그인한 사용자가 해당 챌린지에 참여 중인지 검증
            - 참여하지 않은 경우 403 Forbidden 반환
        3. `group_challenge_verifications` 테이블에서 해당 챌린지 ID에 해당하는 인증 내역을 조회
            - 인증 결과가 존재하는 인증만 필터링
            - 최신 순 정렬 (`id` DESC)
            - 커서 기반 페이지네이션 적용: `id < :cursorId`
            - 기본 페이지 크기: 20개
        4. 각 인증 내역에 대해 다음 정보 포함하여 응답 구성
            - 인증 ID, 작성자 닉네임, 작성자 프로필 이미지, 인증 이미지 URL, 인증 설명
        5. 결과가 없을 경우, 응답 필드에는 빈 배열 전달
        6. 다음 페이지 유무(`hasNext`) 및 마지막 인증 ID(`lastCursorId`)도 함께 전달
    - **트랜잭션 관리**
        - 단순 조회 API이므로 트랜잭션 불필요
        - 일관된 결과를 보장하기 위해 `READ COMMITTED` 권장
- **예상 사용 시나리오**
    - 단체 챌린지 상세 화면에서 유저 인증 이미지를 리스트로 보여주는 UI에서 호출
    - 초기 로딩 시 `cursorId` 없이 요청, 이후 무한 스크롤 시 마지막 ID 기반으로 추가 호출
- **비고**
    - 커서 기반 페이지네이션은 ID 정렬 기준으로 하기 때문에 `ORDER BY id DESC` 와 `id < :cursorId` 조건이 함께 적용되어야 합니다.
    - 닉네임, 프로필 이미지, 인증 이미지, 설명은 각 테이블 간 `JOIN` 또는 DTO 내 서비스 조합으로 구성

## 데이터베이스 스키마 (ERD)

![스크린샷 2025-04-28 오전 12.38.10.png](attachment:0180298c-5940-4da0-903c-63373471966a:스크린샷_2025-04-28_오전_12.38.10.png)

![스크린샷 2025-04-28 오전 12.55.15.png](attachment:fa8d698a-ce67-4d37-90ef-faca0b2789e0:스크린샷_2025-04-28_오전_12.55.15.png)

![스크린샷 2025-04-28 오전 12.38.17.png](attachment:1b57e357-fb70-4160-ba29-b1c5c90b91e3:스크린샷_2025-04-28_오전_12.38.17.png)

![스크린샷 2025-04-28 오후 5.22.41.png](attachment:ad103b5d-5833-4c63-bdaf-e5f78de3d309:스크린샷_2025-04-28_오후_5.22.41.png)

![스크린샷 2025-04-28 오전 12.54.45.png](attachment:72c2983e-76c8-422c-a650-0b443a39cd84:스크린샷_2025-04-28_오전_12.54.45.png)

## **사용 기술 (Optional)**

- **Backend:** Java / Spring Boot 3.4.5
- **Database:** MySQL 8.0.41
- **Cache / Session / Queue:** Redis (AccessToken 블랙리스트 및 인증 결과 저장, AI 결과 polling 처리)
- **AI 통신:** RESTful API + Redis Pub/Sub + 비동기 이벤트 처리
- **Storage:** AWS S3 (인증 이미지 업로드 및 URL 전달)
- **Infrastructure:** AWS (EC2, RDS, S3, ElastiCache)

# **이외 고려사항들 (Other Considerations) (Optional)**

- **비동기 인증 처리 설계:**
    - 인증 요청은 백엔드에서 AI 서버로 직접 POST 요청으로 전송하며, AI 서버가 Redis MQ에 넣고 비동기 처리 → 결과를 다시 백엔드로 POST 전송
    - 사용자에게는 인증 결과가 바로 반환되지 않고, polling 기반으로 결과를 지속 조회
    - ~~인증 요청 → 결과 수신까지 Redis key-value로 임시 상태 유지 (`result: null` → `true/false`)~~
- **트랜잭션 처리:**
    - 인증 제출 시 인증 로그와 Redis 상태 동시 업데이트 (Atomic 보장 필요)
    - 인증 결과 도착 시 DB 저장 및 Leaf 포인트 지급 등 일괄 트랜잭션 처리 필요
- **성능 고려사항:**
    - 인증 목록 및 결과 조회 API는 high-read API → 커서 기반 페이지네이션 도입
    - 인증 결과 polling API는 일정 주기 이상 호출 시 rate-limit 고려 필요
- **보안 및 권한 검증:**
    - 인증 결과 조회 시 본인 참여 여부 검증
    - AI ↔ BE 간 통신은 내부 API로 구성하고, API Key 또는 IP 화이트리스트 적용 예정

# **함께 논의하고 싶은 내용 (Open Questions) (Optional)**

- **AI → BE 인증 결과 재시도 로직:**
    
    인증 결과 전송에 실패한 경우(500 응답 등), AI 서버 측에서 재시도 로직을 가질지 혹은 백엔드에서 polling 상태를 타임아웃으로 간주할지 결정 필요
    
    → [관련자: AI 개발자 @이름, 백엔드 @김시은]
    
- **인증 보관 정책 및 이미지 저장 기간:**
    
    인증 이미지 및 결과 데이터의 보관 기간 (예: 30일 후 자동 삭제) 여부에 대한 기준 설정 필요
    
    → 환경 이슈 고려 시 장기 보관 불필요할 수도 있음
    

# **용어 정의 (Glossary) (Optional)**

| 용어 | 설명 |
| --- | --- |
| 인증(Verification) | 사용자가 단체/개인 챌린지 수행을 증명하기 위해 제출한 이미지 + 텍스트 데이터 |
| 인증 결과(Result) | AI가 판단한 인증 성공 여부<br>- true: 인증 성공<br>- false: 인증 실패<br>- null: AI로부터 결과 미도착 상태 (polling 필요) |
| Polling | 프론트에서 주기적으로 결과 도착 여부를 확인하기 위해 서버에 GET 요청을 보내는 방식 |
| AI Verification Server | 인증 이미지를 받아 자체 모델로 판단한 후 결과(`result: true/false`)를 백엔드에 비동기로 전달하는 시스템 |