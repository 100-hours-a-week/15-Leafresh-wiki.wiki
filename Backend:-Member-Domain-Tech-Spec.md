# **배경 (Background)**

- **프로젝트 목표 (Objective):** 사용자 친화적인 마이페이지 시스템을 구현하여 사용자가 자신의 활동 내역을 직관적으로 확인하고, 리워드 및 피드백 기능을 통해 플랫폼 내 지속적인 참여를 유도함
    - **Key Result 1:** 회원정보 수정 기능 성공률 100% 유지 (닉네임/프로필 이미지 기준)
    - **Key Result 2:** 마이페이지 기반 뱃지 및 나뭇잎 조회 응답 시간 200ms 이내
    - **Key Result 3:** 주간 활동 피드백 요청 기능의 주간 이용률 30% 이상 달성
- **문제 정의 (Problem):**
    - 사용자가 자신의 활동 정보를 확인하거나 수정할 수 있는 통합된 마이페이지 기능 부재
    - 인증 챌린지 및 보상 시스템이 분산되어 있어 사용자의 리워드 이해도 및 접근성이 낮음
    - 일주일간의 챌린지 참여 패턴에 기반한 인사이트 또는 피드백 제공이 어려움
- **가설 (Hypothesis):**
    
    통합 마이페이지 도메인을 통해 회원 정보, 참여 내역, 리워드, 피드백을 한 곳에서 확인 가능하게 하면 사용자 만족도와 플랫폼 내 체류 시간이 동시에 증가할 것이다.
    

# **목표가 아닌 것 (Non-goals) (Optional)**

# **설계 및 기술 자료 (Architecture and Technical Documentation)**

## API 명세

## 회원 정보 조회 API

- **API 명세**
    - `GET /api/members`
    - 로그인한 사용자의 닉네임, 프로필 이미지, 나무 성장 단계 정보 조회
- **권한**
    - 로그인한 사용자 (IsAuthenticatedUser)
- **처리 로직**
    1. AccessToken에서 사용자 식별값(memberId) 추출
    2. memberId 기준으로 `members`, `tree_levels` 테이블 조인 조회
    3. 존재하지 않을 경우 404 반환
    4. 권한이 없는 경우 403 반환
    5. 결과 객체에 nickname, profileImageUrl, tree 정보 구성하여 응답

### 회원 정보 수정 API

- **API 명세**
    - `PATCH /api/members`
    - 수정 가능 필드: nickname (중복 불가), imageUrl
- **권한**
    - 로그인한 사용자 (IsAuthenticatedUser)
- **Request**
    - Body:
        
        ```json
        {
          "nickname": "string",
          "imageUrl": "string"
        }
        ```
        
- **비즈니스 로직**
    1. `AccessToken`에서 사용자 식별값(`memberId`) 추출
    2. `members` 테이블에서 해당 사용자의 기존 정보 조회
    3. 요청 body 내 전달된 필드에 따라 다음 조건별로 분기 처리:
        - **nickname**
            - null이 아니고 기존 nickname과 다른 경우 → 유효성 검사 수행
            - 이미 사용 중인 nickname 존재 시 `400` 반환
            - 유효할 경우 update 대상 필드에 포함
        - **imageUrl**
            - null이 아니고 기존 imageUrl과 다른 경우 → update 대상 필드에 포함
            - imageUrl은 중복 검사 없이 바로 반영
    4. 변경 대상 필드가 하나도 없을 경우 → `400` 반환 ("변경된 정보가 없습니다.")
    5. update 대상 필드가 있다면:
        - `members` 테이블의 해당 row를 업데이트
        - `updated_at` 갱신
    6. 성공 시 `204 No Content` 반환
- **트랜잭션 처리**
    - 별도의 외부 연동은 없으므로 단일 트랜잭션 내에서 처리
    - nickname 중복 검사 + update는 동일 트랜잭션 내에서 처리
    - 중복 삽입 방지를 위해 nickname에 UNIQUE 제약 필요
    - imageUrl은 별도의 검증 없이 함께 update 처리 가능

### 프로필 카드 조회

- **API 명세**
    - `GET /api/members/profilecard`
    - 사용자의 마이페이지 프로필 카드 정보 제공
    - nickname, tree level, totalLeafPoints, 획득한 뱃지 포함
- **권한**
    - 로그인한 사용자 (IsAuthenticatedUser)
- **처리 로직**
    1. memberId 추출
    2. `members`, `tree_levels`, `member_badges`, `total_leaf_points` 테이블 조인
    3. 최근 획득일 기준 정렬된 뱃지 최대 3개까지 포함

### 뱃지 목록 조회

- **API 명세**
    - `GET /api/members/badges`
    - 사용자가 획득한 모든 뱃지 반환
- **권한**
    - 로그인한 사용자 (IsAuthenticatedUser)
- **처리 로직**
    1. memberId 기반으로 `member_badges` 조회
    2. 각 badge의 imageUrl, name, description 포함
    3. 획득일 기준 정렬

### 나뭇잎 보유량 조회

- **API 명세**
    - `GET /api/members/leaves`
    - 현재 보유 중인 포인트 반환 (currentLeafPoints)
- **권한**
    - 로그인한 사용자 (IsAuthenticatedUser)
- **처리 로직**
    1. memberId로 `currentLeafPoints` 컬럼 조회
    2. 추후 누적 포인트 totalLeafPoints까지 함께 확장 가능

### 생성한 단체 챌린지 목록 조회

- **API 명세**
    - `GET /api/members/challenges/group/created`
    - 커서 기반 페이지네이션 적용
    - Query: `cursorId` (선택)
- **권한**
    - 로그인한 사용자 (IsAuthenticatedUser)
- **처리 로직**
    1. memberId 기준 `group_challenges` 테이블 조회
    2. cursorId 이후 id 기준 정렬 후 10개씩 반환
    3. 응답에 `hasNext`, `lastCursorId` 포함

### 참여한 단체 챌린지 목록 조회

- **API 명세**
    - `GET /api/members/challenges/group/participated`
    - 인증용 챌린지 카드 정보 포함
    - Query: `cursorId`
- **권한**
    - 로그인한 사용자 (IsAuthenticatedUser)
- **처리 로직**
    1. `group_challenge_participant_records` 기준으로 조회
    2. 해당 챌린지 정보와 함께 참여도 통계 포함

### 단체 챌린지 인증 내역 일별 조회 API

- **API 명세**
    - `GET /api/members/challenges/group/participations/{participationId}`
- **권한**
    - 로그인한 사용자 (IsAuthenticatedUser)
- **처리 로직**
    1. path variable로 전달된 participationId로 조회
    2. 해당 인증은 `group_challenge_verifications`에서 day 내림차순으로 정렬
    3. 인증 이미지, 성공 여부 반환

### 피드백 요청 API (프론트→백)

- **API 명세**
    - `GET /api/members/feedback`
- **권한**
    - 로그인한 사용자 (IsAuthenticatedUser)
- **처리 로직**
    1. 해당 주에 피드백 요청 이력이 있는지 확인
    2. 있다면 기존 피드백 반환 (200)
    3. 없다면 AI 서버 요청을 위한 대기 상태로 202 반환

### 피드백 생성 API (백→AI)

- **API 명세**
    - `POST /ai/feedback`
    - Body: personal/group 챌린지 결과 포함
- **비즈니스 로직**
    1. memberId 기반으로 personal/group 챌린지 성공 여부 정리
    2. AI 서버로 피드백 요청 전송
    3. 응답 수신 시 `feedbacks` 테이블에 저장

## 데이터베이스 스키마 (ERD)

- **members**: 회원 기본 정보 (닉네임, 프로필 이미지, 나무 단계 등)
- **member_badges**: 사용자가 획득한 뱃지 정보
- **total_leaf_points**: 사용자의 누적 나뭇잎 보유량
- **current_leaf_points**: 사용자의 현재 나뭇잎 보유량
- **group_challenges**: 단체 챌린지 메타 정보
- **group_challenge_participant_records**: 단체 챌린지 참여 기록
- **group_challenge_verifications**: 단체 챌린지 인증 내역
- **feedbacks**: AI 피드백 요청/응답 로그

## **사용 기술 (Optional)**

- **Backend:** Java / Spring Boot 3.4.5
- **Database:** MySQL 8.0.41
- **Storage:** AWS S3 (프로필 이미지)
- **Infrastructure:** AWS (EC2, RDS, CloudFront)

# **이외 고려사항들 (Other Considerations) (Optional)**

- **보안**: 회원정보 수정 및 피드백 요청 시 인증 토큰 필요, 권한 확인 필수
- **성능**: 단체 챌린지 목록/인증 일별 조회 API는 커서 기반 페이지네이션 적용
- **확장성**: 향후 챌린지 기반 추천 기능 또는 친구에게 프로필 공유 기능 등 연계 가능성 고려

# **함께 논의하고 싶은 내용 (Open Questions) (Optional)**

- **피드백 도메인 위치**: 현재는 `/api/members/feedback`으로 회원정보 관리 내에 포함되어 있으나, 챌린지/AI 연계 기능으로 별도 피드백 도메인으로 분리할 필요성 있는지?
- **단체 챌린지 관련 API의 소속**: URI는 `/api/members/challenges/...`지만, 해당 기능이 챌린지 도메인에 속하는지 또는 마이페이지에 속하는지 정리 필요

# **용어 정의 (Glossary) (Optional)**

| 용어 | 정의 |
| --- | --- |
| 프로필 카드 | 마이페이지에서 사용자 프로필을 카드 형태로 보여주는 데이터 묶음 (닉네임, 나무 단계, 뱃지 포함) |
| 나뭇잎(LeafPoint) | Leafresh에서 사용하는 리워드 포인트 |
| 피드백 | AI가 제공하는 주간 활동 요약 및 제안 메시지 |
| 챌린지 인증 내역 | 사용자가 특정 챌린지에 대해 일자별로 제출한 인증 결과 |