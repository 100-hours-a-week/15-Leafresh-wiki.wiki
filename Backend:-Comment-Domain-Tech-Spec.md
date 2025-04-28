# **배경 (Background)**

- **프로젝트 목표 (Objective):** 사용자 간 활발한 상호작용을 유도하고, 커뮤니티 기능의 중심 축인 댓글 시스템을 통해 게시글의 가치를 확장하며 플랫폼의 체류 시간과 재방문율을 높인다.
    - **핵심 결과 (Key Result) 1:** 2분기 내 댓글 및 대댓글 작성 수 20% 증가 (활성 사용자 기준)
    - **핵심 결과 (Key Result) 2:** 2분기 내 게시글당 평균 댓글 수 15% 증가
    - **핵심 결과 (Key Result) 3:** 사용자 신고/이탈을 유발하는 악성 댓글로 인한 CS 건수 10% 감소
- **문제 정의 (Problem):**
    - 기존 커뮤니티 게시글에 대한 사용자 피드백 경로가 한정되어 있으며, 댓글 기능이 부재하거나 단순 텍스트 저장 방식에 그쳐 대화 흐름을 유지하기 어렵습니다.
    - 대댓글 구조가 지원되지 않아 사용자 간 논의나 공감 표현이 단절되고, 커뮤니티 게시글의 생명 주기가 짧아지는 문제가 있습니다.
    - Soft Delete 없이 댓글이 완전히 삭제되면서 대화 맥락이 끊기거나, 악성 댓글 삭제 여부를 명확히 전달하기 어려운 UX 문제가 있습니다.
- **가설 (Hypothesis):** 계층 구조를 지원하는 댓글/대댓글 시스템과 Soft Delete 방식, 작성자 표시, 인증 기반 권한 제어를 도입하면 커뮤니티 내 피드백 흐름이 자연스럽게 이어지고, 사용자 간 상호작용이 증가하여 커뮤니티의 활력과 안정성이 모두 개선될 것이다.

# **목표가 아닌 것 (Non-goals) (Optional)**

- **댓글에 대한 신고 처리 기능**은 이번 프로젝트 범위에서 제외
- **좋아요/싫어요, 이모지 반응 기능**은 고려하지 않음

# **설계 및 기술 자료 (Architecture and Technical Documentation)**

## API 명세

### 댓글 생성

- **API 명세**
    - `POST /api/posts/{postId}/comments`
- **권한 (Authentication)**
    - 로그인한 사용자 (IsAuthenticatedUser)
- **요청 (Request Body):**
    
    ```json
    {
      "content": "댓글 내용"
    }
    ```
    
- **구현 상세**
    - **비즈니스 로직**
        1. **회원 인증 확인**
            - 인증되지 않은 요청은 401 Unauthorized 반환
        2. **입력값 검증**
            - content가 비어 있거나 null이면 400 Bad Request 반환
            - content 길이 제한 (예: 1자 이상 300자 이하 등) 검증
        3. **게시글 존재 여부 확인**
            - `postId`로 대상 게시글 조회
            - 없을 경우 404 Not Found 반환
        4. **삭제된 게시글 여부 확인**
            - soft delete된 게시글은 댓글 작성 불가. 400 Bad Request 반환
        5. **댓글 저장**
            - `comments` 테이블에 다음 정보와 함께 저장:
                - `member_id`: 현재 로그인한 사용자 ID
                - `post_id`: 게시글 ID
                - `content`: 입력된 댓글 본문
                - `parent_comment_id`: `null` (댓글이므로)
                - `created_at`, `updated_at`: 현재 시간
                - `deleted_at`: `null` (생성 시점 기준)
        6. **응답**
            - 200 OK와 함께 댓글 ID 및 작성자 정보 등 포함한 DTO 반환
    - **트랜잭션 처리**
        - 댓글 저장 로직은 단일 트랜잭션 내에서 처리됨
        - 예외 발생 시 롤백
        - DB 정합성을 보장하기 위해 FK(post_id, member_id)는 ON DELETE RESTRICT 설정
- **추가 고려 사항**
    - **Soft Delete 대응:** 댓글 삭제 시에도 기존 댓글 ID를 참조할 수 있도록 deleted_at으로 관리
    - **댓글 수 증가 처리:** 게시글 테이블 내 댓글 수(comment_count) 컬럼을 활용한다면, 별도 count 증가 로직 포함 가능
    - **알림 기능 확장:** 추후 알림 시스템과 연동하여 댓글 작성 시 게시글 작성자에게 알림 전송 가능

### 대댓글 생성

- **API 명세**
    - `POST /api/posts/{postId}/comments/{commentId}/replies`
- **권한 (Authentication)**
    - 로그인한 사용자 (IsAuthenticatedUser)
- **요청 (Request Body)**
    
    ```json
    {
      "content": "대댓글 내용"
    }
    ```
    
- **구현 상세**
    - **비즈니스 로직**
        1. **회원 인증 확인**
            - 인증되지 않은 요청은 401 Unauthorized 반환
        2. **입력값 유효성 검증**
            - `content`가 비어 있거나 null인 경우 400 Bad Request
            - 길이 제한 (예: 1자 이상 300자 이하 등) 검증
        3. **게시글 및 부모 댓글 존재 여부 확인**
            - `postId`로 게시글 조회, 존재하지 않으면 404 Not Found
            - `commentId`로 부모 댓글 조회, 존재하지 않거나 삭제되었으면 400 Bad Request
        4. **댓글 깊이 검증 (1-depth 제한)**
            - 백엔드에서는 DB에 무한 depth 구조를 허용하지만, UI 상에서는 **1-depth까지만 표현**되도록 제한
        5. **대댓글 저장**
            - `comments` 테이블에 다음 정보와 함께 저장:
                - `member_id`: 현재 로그인한 사용자 ID
                - `post_id`: 게시글 ID
                - `content`: 대댓글 내용
                - `parent_comment_id`: `commentId` (부모 댓글 ID)
                - `created_at`, `updated_at`: 현재 시간
                - `deleted_at`: `null` (생성 시점 기준)
        6. **응답 반환**
            - 200 OK와 함께 대댓글 ID 및 작성자 정보 포함된 DTO 반환
    - **트랜잭션 처리**
        - 댓글 및 대댓글 저장은 단일 트랜잭션 내에서 처리되며, 예외 발생 시 롤백
        - DB 정합성을 위해 FK(post_id, member_id, parent_comment_id)는 ON DELETE RESTRICT로 설정
- **추가 고려 사항**
    - **Soft Delete 대응:** 삭제된 부모 댓글에 대댓글 작성 불가, 이미 삭제된 대댓글은 UI에서 `"삭제된 댓글입니다."`로 노출
    - **대댓글 제한:** DB에서는 무한 depth 구조를 허용하지만, **프론트에서는 댓글과 대댓글(1-depth)까지만 렌더링**되도록 UI/UX를 설계. 서버는 모든 댓글을 트리 구조로 정렬한 뒤, **최상위 댓글의 replies 필드에 직접 연결되는 구조로 가공**하여 응답함으로써, 클라이언트에서는 2레벨까지만 표현되도록 제한
    - **알림 시스템 연계 고려:** 대댓글 작성 시 부모 댓글 작성자에게 알림 발송 가능

### 댓글 수정

- **API 명세**
    - `PUT /api/posts/{postId}/comments/{commentId}`
- **권한:**
    - 로그인한 사용자 (`IsAuthenticatedUser`)
    - 해당 댓글의 작성자만 수정 가능
- **요청 (Request Body):**
    
    ```json
    {
      "content": "수정된 댓글 내용"
    }
    ```
    
- **구현 상세**
    - **비즈니스 로직**
        1. PathVariable의 `postId`, `commentId`로 대상 댓글을 조회함
        2. **댓글 존재 여부 및 소프트 삭제 여부** 확인
            - 댓글이 존재하지 않거나 삭제된 경우 400 또는 404 응답
        3. **작성자 권한 검증**
            - 현재 로그인한 사용자가 댓글의 작성자인지 확인
            - 권한이 없을 경우 403 응답
        4. **댓글 본문 유효성 검증**
            - 비어 있거나 null이면 400 에러 처리
        5. 댓글의 `content` 필드 수정 및 `updatedAt` 갱신
        6. 저장소에 반영 (`commentRepository.save`)
        7. 수정된 댓글 정보를 응답
    - **트랜잭션 관리**
        - 단일 쿼리 기반이므로 일반 트랜잭션 처리 가능
        - 예외 발생 시 롤백 처리 (e.g., DB 오류)

### 댓글 삭제

- **API 명세**
    - `DELETE /api/posts/{postId}/comments/{commentId}`
- **권한**
    - 로그인한 사용자 (`IsAuthenticatedUser`)
    - 해당 댓글의 작성자만 삭제 가능
- **구현 상세**
    - **비즈니스 로직**
        1. `postId`, `commentId` 경로 변수로 해당 댓글 조회
        2. 댓글 존재 여부 및 삭제 여부 확인
            - 이미 삭제된 경우 400 반환 ("이미 삭제된 댓글입니다.")
            - 존재하지 않는 경우 404 반환 ("댓글을 찾을 수 없습니다.")
        3. 작성자 권한 검증
            - 현재 로그인한 사용자가 댓글의 작성자인지 확인
            - 권한이 없는 경우 403 반환
        4. **Soft Delete 처리**
            - `deleted_at` 필드에 현재 시간 저장
            - 댓글 본문 등은 유지하되, UI에서는 "삭제된 댓글입니다." 등으로 마스킹하여 표시
        5. 연관 대댓글 존재 여부와 무관하게 부모 댓글은 단독 삭제 가능
            - 단, 대댓글이 존재하더라도 댓글 본문은 "삭제된 댓글입니다."로 노출됨
        6. 댓글 상태 저장 후 200 반환
    - **트랜잭션 관리:**
        - 단일 row update 기반 soft delete이므로 일반 트랜잭션 처리 가능
        - 예외 발생 시 롤백

## 데이터베이스 스키마 (ERD)

![스크린샷 2025-04-28 오전 10.35.03.png](attachment:cde471b3-98d8-436c-9a15-79abab170155:스크린샷_2025-04-28_오전_10.35.03.png)

## **사용 기술 (Optional)**

- **Backend:** Java / Spring Boot 3.4.5
- **Database:** MySQL 8.0.41
- **Cache:** Redis 7.x (댓글 수 캐싱, 인기 게시글 기반 정렬 등)
- **Infrastructure:** AWS (EC2, RDS, S3)

# **이외 고려사항들 (Other Considerations) (Optional)**

- **삭제된 부모 댓글이 있어도 대댓글은 유지됨**
    - 삭제된 부모 댓글은 `"삭제된 댓글입니다."`로 마스킹 처리되며, 자식 댓글(대댓글)은 그대로 노출됨
    - 프론트에서는 deleted 상태를 감지하여 UI 상에서 처리
- **댓글 작성/삭제 시 게시글 댓글 수 캐싱 업데이트 고려** (조회 성능 개선)
    - 게시글 상세 조회 시 댓글 수를 실시간 집계하지 않고, 별도 캐시(또는 denormalized column)로 관리
    - 댓글 작성/삭제/복구 시 캐시 값 업데이트 필요 (예: Redis 또는 DB 트리거 + Scheduled Batch)
- **댓글 수 조회 시 Soft Delete 처리 필수**
    - `deleted_at IS NULL` 조건이 기본 필터로 들어가야 하며, 정렬/페이징에서도 제외되어야 함
- **댓글 작성 시 알림 전송 기능 확장 고려**
    - 추후 알림(예: 게시글 작성자에게 "새 댓글이 달렸습니다") 기능과의 연결을 염두에 둠
    - 비동기 메시징(Pub/Sub or MQ) 연동 가능성 고려
    

# **함께 논의하고 싶은 내용 (Open Questions) (Optional)**

- **댓글 수 기준 캐싱 전략**
    - Redis에 key-value로 관리하는 경우, 게시글 삭제/복구/수정과의 일관성 유지 전략 협의 필요

# **용어 정의 (Glossary) (Optional)**

| 용어 | 정의 |
| --- | --- |
| Top-level 댓글 | parent_comment_id가 null인 댓글 (즉, 원댓글) |
| 대댓글 | parent_comment_id가 존재하는 댓글 |
| Soft Delete | 실제 삭제하지 않고 deleted_at 필드에 타임스탬프를 기록해 삭제 여부만 구분 |
| Comment Hierarchy | 댓글 → 대댓글 구조를 표현하는 계층 (프론트는 1-depth까지만 렌더링) |
| Replies[] | 댓글 응답 객체의 하위 배열로, 대댓글이 포함된 필드 |
| Deleted 댓글 | deleted_at IS NOT NULL 상태인 댓글로, 내용은 마스킹 처리됨 |
| Comment Count | Soft Delete를 제외한 댓글 + 대댓글 수를 의미하며, 게시글 정보에 포함됨 |