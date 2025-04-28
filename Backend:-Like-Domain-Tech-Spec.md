# **배경 (Background)**

- **프로젝트 목표 (Objective):** 커뮤니티 게시글에 대한 실시간 반응 기능을 통해 사용자 참여를 유도하고, 인기 콘텐츠를 효율적으로 노출하여 플랫폼 활성화를 도모한다.
    - **핵심 결과 (Key Result) 1:** 좋아요 기능 도입 후, 게시글당 평균 반응 수(좋아요 + 댓글) 20% 증가
    - **핵심 결과 (Key Result) 2:** 인기글 정렬에 좋아요 수 반영 후, 상위 게시글의 평균 조회수 15% 증가
    - **핵심 결과 (Key Result) 3:** Redis 캐시 기반 좋아요 수 조회 API 응답 속도 150ms 이하 달성
- **문제 정의 (Problem):**
    - 현재 커뮤니티 게시글에는 좋아요 기능이 없어 사용자 반응을 유도하기 어려움
    - 콘텐츠 소비에 대한 지표가 조회수와 댓글 수에만 의존해, 인기글을 효율적으로 선별하기 어려움
    - 인기글 정렬 시 실시간성과 정확성을 모두 확보할 수 있는 수단 부족
- **가설 (Hypothesis):** 좋아요 기능을 도입하고, 좋아요 수를 기반으로 인기글 정렬 및 캐싱 전략을 적용하면 사용자 참여율이 증가하고, 콘텐츠 소비 흐름이 개선될 것이다.

# **목표가 아닌 것 (Non-goals) (Optional)**

- 비회원 좋아요 기능 도입 (회원만 좋아요 가능)
- 싫어요(비추천) 기능 도입
- 좋아요 알림 기능 (이번 범위 제외)

# **설계 및 기술 자료 (Architecture and Technical Documentation)**

## API 명세

### 좋아요 추가/취소

- **API 명세**
    - `POST /api/posts/{postId}/likes`
- **권한**
    - 로그인한 사용자 (IsAuthenticatedUser)
- **구현 상세**
    - **비즈니스 로직**
        1. **게시글 유효성 검사**
            - `{postId}`에 해당하는 게시글 존재 여부 확인
            - 존재하지 않거나 삭제된 게시글일 경우 400 또는 404 반환
        2. **사용자 인증 및 권한 확인**
            - 로그인된 사용자 정보 조회
            - 로그인하지 않은 경우 401 Unauthorized 반환
        3. **좋아요 기록 확인**
            - `likes` 테이블에서 현재 사용자가 해당 게시글에 대해 좋아요를 이미 눌렀는지 확인
                - `deleted_at IS NULL` 조건 포함하여 active 상태만 확인
            - 없다면 → **좋아요 추가**
                - 새 `likes` 엔티티 생성 및 저장 (member_id, post_id, created_at)
            - 있다면 → **좋아요 취소**
                - 해당 row의 `deleted_at`에 현재 타임스탬프 저장 (Soft Delete 처리)
        4. **게시글 캐시된 좋아요 수 갱신**
            - Redis 등 캐시 저장소에 게시글별 좋아요 수가 있다면,
                - 좋아요 추가 시 `INCR`
                - 좋아요 취소 시 `DECR`
            - 동시성 문제 없는 범위에서 처리 가능
    - **트랜잭션 처리**
        - 좋아요 생성/삭제, 캐시 수 갱신은 하나의 트랜잭션 단위로 처리
        - 예외 발생 시 롤백되어야 함
    

### 좋아요 개수 조회

- **API 명세**
    - `GET /posts/{postId}/likes/count`
- **권한**
    - 인증 여부 무관 (모든 사용자 접근 가능)
- **구현 상세**
    - **비즈니스 로직**
        1. **게시글 유효성 검증**
            - `{postId}`에 해당하는 게시글이 존재하는지 조회
            - 존재하지 않거나 `deleted_at`이 설정된 경우 400 또는 404 반환
        2. **좋아요 수 조회**
            - Redis 등 캐시 저장소에서 해당 게시글의 좋아요 수가 존재할 경우 캐시에서 직접 조회 (`key = likes:post:{postId}`)
            - 캐시가 없다면 DB에서 조회:
                
                ```sql
                SELECT COUNT(*) FROM likes
                WHERE post_id = :postId AND deleted_at IS NULL
                ```
                
        3. **캐시 갱신 전략 (Optional)**
            - 캐시 미스 발생 시 DB 조회 후 Redis에 저장 (TTL 설정 가능)
            - 좋아요 추가/취소 시 캐시 값을 즉시 갱신하므로 조회 시에는 따로 갱신하지 않음
    - **트랜잭션 처리**
        - 읽기 전용이므로 트랜잭션 불필요
        - 단, 캐시/DB의 정합성이 중요한 경우 미들웨어 차원에서 consistency 전략 검토 필요 (예: 캐시 무효화 타이밍)

## 데이터베이스 스키마 (ERD)

![image](https://github.com/user-attachments/assets/82fce5ca-9e2f-4b3e-a66d-962aa876d0bd)

## **사용 기술 (Optional)**

- **Backend:** Java / Spring Boot 3.4.5
- **Database:** MySQL 8.0.41
- **Cache:** Redis 7.x (좋아요 수 캐싱 및 순위 계산)
- **Infrastructure:** AWS (EC2, RDS, ElastiCache, S3)

# **이외 고려사항들 (Other Considerations) (Optional)**

- **Soft Delete 처리**
    - 좋아요는 삭제 시 `deleted_at`을 기록하여 논리 삭제 처리함
    - 동일 사용자가 다시 좋아요를 누르면 복구되며, 중복 row를 만들지 않음 (member_id + post_id unique index 고려)
- **좋아요 수 캐싱 처리**
    - Redis의 key-value 구조(`likes:post:{postId}`)를 이용하여 실시간 count 조회 처리
    - 좋아요 추가/취소 시 Redis에 즉시 반영하고, DB와 주기적 동기화
- **데이터 정합성 및 트랜잭션**
    - 좋아요 추가/취소는 단일 트랜잭션으로 처리 (likes 테이블 삽입/삭제 또는 복구)
    - 캐시 반영까지 포함하는 경우, Redis 반영 실패 시 롤백 또는 재시도 로직 필요
- **조회 성능 최적화**
    - 게시글 목록/상세 API에서 좋아요 수가 자주 조회되므로 Redis 캐시 우선 사용
    - Soft Delete가 적용된 데이터는 집계에서 제외되도록 쿼리 최적화 필요

# **함께 논의하고 싶은 내용 (Open Questions) (Optional)**

- **좋아요 중복 방지 처리 방식**
    - 현재는 member_id + post_id 조합으로 중복을 막고 있으나, 병렬 요청 시 동시성 문제 발생 가능성 있음
    - DB unique index 에러로 막는 방식 vs Redis 기반 분산 락 검토 필요
- **좋아요 수 갱신 시점과 기준**
    - Redis → DB로의 동기화 주기를 어떤 기준으로 할지
    - 실시간 통계와 정확한 집계 간 trade-off 조율 필요
- **Soft Delete vs 하드 삭제**
    - 삭제된 게시글이나 회원이 좋아요 기록을 가지고 있을 때 어떻게 처리할지
    - 예: 탈퇴 회원의 좋아요 기록을 남길지 여부 (정책 정리 필요)

# **용어 정의 (Glossary) (Optional)**