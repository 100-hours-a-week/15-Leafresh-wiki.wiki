# **배경 (Background)**

- **프로젝트 목표 (Objective):** 사용자가 환경 관련 경험과 정보를 자유롭게 공유할 수 있는 커뮤니티 기능을 제공하여 서비스의 유저 리텐션과 참여도를 높인다.
    - **핵심 결과 (Key Result) 1:** 2개월 내 게시글 작성 수 500건 이상 달성
    - **핵심 결과 (Key Result) 2:** 게시글 평균 댓글 수 3건 이상 달성
    - **핵심 결과 (Key Result) 3:** 비로그인 사용자 유입 중 회원가입 전환율 10% 확보
- **문제 정의 (Problem):**
    - 사용자 간 상호작용 수단이 제한되어 있어 커뮤니티의 활성화가 어려움
    - 이미지/해시태그 기반 콘텐츠 공유 기능이 부족하여 콘텐츠의 다양성 부족
    - 게시글이 많아질 경우, 필터 및 검색 기능 부족으로 정보 탐색이 어려워질 수 있음
- **가설 (Hypothesis):** 이미지 첨부와 해시태그 기능을 제공하고, 인기 글/최신 글 탐색이 쉬운 구조를 설계하면 사용자 참여와 만족도가 모두 증가할 것이다.

# **목표가 아닌 것 (Non-goals) (Optional)**

# **설계 및 기술 자료 (Architecture and Technical Documentation)**

## API 명세

### **게시글 전체 조회 API**

- **API 명세**
    - **Method / URI:** `GET /api/posts`
- **권한**
    - 로그인/비로그인 사용자 모두 접근 가능
    - 로그인 여부에 따라 `isLiked`는 false로 고정되거나 true/false 응답
- **요청 파라미터 (Query Parameters)**
    
    
    | 이름 | 타입 | 필수 여부 | 설명 |
    | --- | --- | --- | --- |
    | input | String | 선택 | 게시글 제목, 본문 내용 검색 키워드 |
    | cursorId | Long | 선택 | 커서 기반 페이징 기준 게시글 ID |
    | filter | String | 선택 | 필터 조건 (e.g., `latest`, `popular`) |
    - **기본 정렬:** 최신순 (createdAt DESC)
    - **페이징:** 커서 기반 (1회 요청 최대 20개)
- **구현 상세**
    - **비즈니스 로직**
        1. `deleted_at IS NULL` 조건으로 soft delete 제외
        2. `input` 값이 있을 경우 `title` 또는 `content` 컬럼에 대해 `LIKE` 검색 수행
        3. `cursorId`가 있을 경우 `id < cursorId` 조건으로 페이징 처리
        4. `filter=popular`이면 `like_count DESC, id DESC` 정렬 적용
        5. 게시글 조회 시 다음 정보 포함:
            - 게시글 ID, 제목, 작성자 닉네임
            - 좋아요 수, 댓글 수, 조회 수
            - 해시태그 목록 (최대 5개)
            - 게시글 생성일/수정일
        6. 다음 페이지가 있는 경우 `hasNext: true`, 없으면 `false` 반환
    - **비즈니스 로직 고려 사항**
        - 비로그인 사용자도 전체 목록 조회 가능하므로 인증 여부에 따른 분기 처리 필요
        - `isLiked` 필드는 로그인 사용자에 한해 `post_likes` 테이블에서 현재 사용자가 좋아요 누른 상태 확인
        - 게시글이 너무 많아질 경우 조회 성능 보장을 위해 아래 인덱스 필요:
            - `(deleted_at, id)` 또는 `(created_at DESC)`
            - `(like_count DESC)` (인기순 정렬용)
            - `(title, content)`에 대한 `FULLTEXT` 인덱스 고려 가능
    - **트랜잭션 처리**
        - 본 API는 읽기 전용이며 DB 쓰기 연산이 없기 때문에 트랜잭션 필요 없음
        - 단, **조회수 증가 로직이 포함된다면**, 트랜잭션 내에서 `view_count + 1` 처리를 atomic하게 관리하거나 비동기 큐 또는 Redis로 별도 처리 필요

### 게시글 상세 조회

- **API 명세**
    - **Method / URI:** `GET /api/posts/{postId}`
- **권한:**
    - 로그인/비로그인 사용자 모두 접근 가능
    - 단, 좋아요 여부(`isLiked`)는 로그인 사용자만 확인 가능하며, 비로그인은 `false` 고정
- **요청 파라미터**
    
    
    | 이름 | 타입 | 위치 | 필수 여부 | 설명 |
    | --- | --- | --- | --- | --- |
    | postId | Long | Path | O | 조회할 게시글 ID |
    | Authorization | String | Header | 선택 | JWT 토큰 (로그인 사용자일 경우 전달) |
- **구현 상세**
    - **요청 처리 흐름**
        1. `postId`를 기반으로 `posts` 테이블에서 게시글 조회 (`deleted_at IS NULL` 조건 포함)
        2. 존재하지 않으면 404 반환
        3. 게시글 데이터 조회 시 다음 정보 포함:
            - 제목, 내용, 작성자 닉네임 + 프로필 이미지
            - 생성일, 수정일, 좋아요 수, 댓글 수, 조회 수
            - 이미지 리스트 (순서 포함)
            - 해시태그 리스트 (순서 포함)
        4. 비로그인 사용자일 경우에도 응답 제공 (단, `isLiked`는 false 고정)
        5. 로그인 사용자는 `post_likes` 테이블에서 현재 사용자가 해당 게시글에 좋아요를 눌렀는지 여부 확인하여 `isLiked` 반영
        6. 응답 직전에 `view_count` 1 증가 처리
    - **비즈니스 로직**
        - **조회수 증가:**
            - `view_count`는 사용자 로그인 여부 관계없이 항상 1 증가
            - 트랜잭션 처리 없이 별도 처리 가능하지만 성능과 무결성 고려해 Redis 등으로 비동기 집계 고려 가능
            - 비정상적인 조회 증가 방지를 위한 추가 조건(ex. 같은 유저가 10초 내 재요청 시 제외)도 차후 고려
        - **이미지/해시태그 정렬:**
            - `post_images`, `post_hashtags`는 `sequence_number` 기준으로 정렬된 리스트로 응답
            - soft delete된 이미지(`deleted_at IS NOT NULL`)는 제외
        - **좋아요 여부 확인:**
            - 로그인 사용자만 `post_likes` 테이블에서 `(member_id, post_id)` 존재 여부로 `isLiked` 확인
            - 비로그인 사용자에게는 `isLiked: false` 고정
    - **트랜잭션 처리**
        - 본 API는 기본적으로 읽기-only이지만, **조회수 증가 로직**이 포함되는 경우 다음 중 하나 선택:
            - **옵션 1:** 단순 SQL `UPDATE posts SET view_count = view_count + 1 WHERE id = :postId`
            - **옵션 2:** Redis에 `view:{postId}` 키로 증가시키고, 주기적으로 batch update 처리 (선택한 방안)

### 게시글 생성

- **API 명**
    - **Method / URI:** `POST /api/posts`
- **권한:**
    - 로그인한 사용자 (IsAuthenticatedUser)
- **요청 (Request Body)**
    - `title` (`String`, 필수): 게시글 제목 (100자 이내)
    - `content` (`String`, 필수): 게시글 본문 (최대 길이 제한 없음)
    - `hashtags` (`List<String>`, 선택): 해시태그 목록, 중복 불가
    - `imageUrls` (`List<String>`, 선택): 업로드된 이미지의 S3 URL
    - `sequenceNumberMap` (`Map<String, Integer>`, 선택): 이미지 순서 지정 (URL → 정렬 순서)
- **구현 상세**
    - **처리 로직**
        1. 로그인 사용자 확인 (`@AuthenticationPrincipal`)
        2. 제목과 본문 필수값 검증
        3. 금지 해시태그 확인 (`hashtags.status = BLOCKED` 존재 시 400 반환)
        4. 새로운 해시태그는 `hashtags` 테이블에 INSERT (중복은 무시), 상태는 `ACTIVE`로 등록
        5. 게시글 등록 (`posts` 테이블에 INSERT)
        6. 이미지가 존재하면 `post_images` 테이블에 이미지 URL 및 정렬 순서 저장 (`deleted_at IS NULL`)
        7. 해시태그가 존재하면 `post_hashtags` 테이블에 연결 (`sequence_number` 순서 포함)
        8. 응답으로 생성된 게시글 ID 반환
    - **비즈니스 로직**
        - **금지 해시태그 처리:**
            - `hashtags` 테이블에서 `content IN :hashtags` 조회
            - BLOCKED 상태 존재 시 요청 거절 (`400` 에러 반환)
        - **해시태그 처리:**
            - 중복 제거 → 대소문자 무시
            - 존재하지 않는 해시태그는 새로 생성 (status=ACTIVE)
        - **이미지 순서 지정:**
            - `sequenceNumberMap`이 없으면 `imageUrls` 순서대로 자동 정렬
            - 있는 경우 매핑된 순서로 `post_images.sequence_number` 저장
        - **소프트 삭제 구조 적용:**
            - post_images, post_hashtags는 soft delete 고려하여 `deleted_at IS NULL` 조건 필수
    - **트랜잭션 처리**
        - 다음 항목은 하나의 트랜잭션으로 처리:
            - 게시글 등록
            - 해시태그 연동 및 생성
            - 이미지 정보 저장
        - 실패 시 전체 롤백 처리

### 게시글 수정

- **API 명세**
    - **Method / URI:** `PATCH /api/posts/{postId}`
- **권한**
    - 로그인한 사용자 (IsAuthenticatedUser)
    - 해당 게시글의 작성자만 수정 가능 (`post.member_id == 현재 사용자 id`)
- **요청 (Request Body)**
    - `title` (`String`, 선택): 게시글 제목 (100자 이내)
    - `content` (`String`, 선택): 게시글 본문
    - `hashtags` (`List<String>`, 선택): 수정할 해시태그 목록 (중복/금지어 검사 필요)
    - `images.keep` (`List<{ id: Long, sequenceNumber: Int }>`, 선택): 유지할 기존 이미지 ID와 순서
    - `images.new` (`List<{ url: String, sequenceNumber: Int }>`, 선택): 새로 추가된 이미지 URL과 순서
    - `images.deleted` (`List<Long>`, 선택): 삭제할 기존 이미지 ID 목록
- **구현 상세**
    - **비즈니스 로직**
        1. `postId`로 게시글 조회 (`deleted_at IS NULL`)
        2. 작성자와 현재 사용자 일치 여부 확인 (403 반환 조건)
        3. 필드별 유효성 검증:
            - `title`, `content`가 비어 있을 경우 400 반환
            - `hashtags`에 BLOCKED 상태 해시태그 포함 시 400 반환
            - `hashtags` 중복 검사
        4. `hashtags` 처리:
            - 기존 `post_hashtags` soft delete 처리
            - 새 해시태그는 `hashtags` 테이블에 upsert (`status=ACTIVE`)
            - `post_hashtags` 테이블 재삽입
        5. `post_images` 처리:
            - 삭제 대상은 `deleted_at` timestamp 갱신
            - `keep` 대상은 `sequence_number` 업데이트
            - `new` 대상은 새로운 row insert
        6. 게시글 제목/내용 수정 (title, content, updated_at)
    - **트랜잭션 관리**
        - 게시글, 해시태그, 이미지 변경은 단일 트랜잭션으로 처리
        - 하나라도 실패 시 전체 롤백

### 게시글 삭제

- **API 명세**
    - **Method / URI:** `DELETE /api/posts/{postId}`
- **권한**
    - 로그인한 사용자 (IsAuthenticatedUser)
    - 해당 게시글의 작성자만 삭제 가능
- **구현 상세**
    - **비즈니스 로직**
        1. `postId`로 게시글 조회 (`deleted_at IS NULL` 조건)
        2. 게시글 존재 여부 확인. 없거나 이미 삭제된 경우 400 또는 404 반환
        3. 로그인한 사용자가 해당 게시글 작성자인지 확인
            - `post.member_id != 현재 사용자 id` → 403 반환
        4. 다음 데이터를 soft delete 처리 (deleted_at 현재 시간으로 업데이트):
            - `posts.deleted_at`
            - `post_images.deleted_at`
            - `post_hashtags.deleted_at`
        5. 댓글 및 좋아요는 삭제하지 않음 (데이터 보존 목적). 추후 관리자로 별도 삭제 가능
    - **트랜잭션 관리**
        - 게시글 및 연관 리소스 soft delete는 단일 트랜잭션 내에서 처리
        - 하나라도 실패하면 전체 롤백 처리
- **기타 고려사항**
    - **Soft Delete 처리 기준**
        - 게시글 삭제 시 연관된 이미지(post_images), 해시태그(post_hashtags)는 cascade soft delete
        - 댓글(comment), 좋아요(post_likes)는 보존 (기획에 따라 향후 추가 삭제 가능)
    - **조회 시 필터링 필요**
        - 모든 게시글 조회, 상세 조회 시 `deleted_at IS NULL` 조건을 반드시 포함해야 함

## 데이터베이스 스키마 (ERD)

![스크린샷 2025-04-28 오전 10.09.54.png](attachment:4c9cf74c-2308-4c0f-b2f9-4be5cbaec296:스크린샷_2025-04-28_오전_10.09.54.png)

![스크린샷 2025-04-28 오전 10.10.04.png](attachment:c2703400-a5db-407d-82c7-d28a51a05875:스크린샷_2025-04-28_오전_10.10.04.png)

![스크린샷 2025-04-28 오전 10.10.09.png](attachment:76232d53-d40a-4c34-959d-737bf582e04d:스크린샷_2025-04-28_오전_10.10.09.png)

![스크린샷 2025-04-28 오전 10.10.17.png](attachment:658a752f-73d7-4778-9154-aa84a46d3b33:스크린샷_2025-04-28_오전_10.10.17.png)

## **사용 기술 (Optional)**

- **Backend:** Java / Spring Boot 3.4.5
- **Database:** MySQL 8.0.41
- **Cache:** Redis 7.x (조회수 증가 및 인기 글 캐싱 고려)
- **Storage:** AWS S3 (게시글 이미지 업로드)
- **Infrastructure:** AWS (EC2, RDS, CloudFront)

# **이외 고려사항들 (Other Considerations) (Optional)**

- **성능:** 조회 API는 인덱스 설정 및 N+1 방지 처리 필요
- **정합성:** 게시글과 이미지/해시태그 관계 처리 시 트랜잭션으로 일관성 보장
- **보안:** 게시글 작성/수정 시 사용자 권한 필수 확인

# **함께 논의하고 싶은 내용 (Open Questions) (Optional)**

# **용어 정의 (Glossary) (Optional)**