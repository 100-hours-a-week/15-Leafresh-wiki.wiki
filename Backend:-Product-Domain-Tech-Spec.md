# **배경 (Background)**

- **프로젝트 목표 (Objective):** 사용자에게 리워드 기반 상품을 제공하고, 친환경 챌린지 참여 유도 및 동기부여를 강화한다.
    - **핵심 결과 (Key Result) 1:** 사용자 리워드 사용률 80% 이상 달성
    - **핵심 결과 (Key Result) 2:** 타임딜 상품 클릭률 30% 이상 유도
    - **핵심 결과 (Key Result) 3:** 일반 상품 목록 조회 시 평균 응답 시간 150ms 이내
- **문제 정의 (Problem):**
    - 정렬/검색/필터링 기능 없이 모든 상품을 일괄 조회할 경우 사용자 경험 저하 및 서버 부하 우려
    - 타임딜 상품은 유효 기간 동안만 유의미하므로 상태 관리 필요
    - 상품 재고 상태와 판매 상태(일시 품절/타임딜 종료 등)를 명확하게 구분해야 함
- **가설 (Hypothesis):** 커서 기반 페이지네이션과 상태별 상품 분리 조회를 통해 사용자 UX와 서버 응답 성능을 동시에 개선할 수 있다.

# **목표가 아닌 것 (Non-goals) (Optional)**

# **설계 및 기술 자료 (Architecture and Technical Documentation)**

## API 명세

### 일반 상품 목록 조회

- **API 명세**
    - `GET /api/store/products`
- **권한**
    - 인증 불필요 (모든 사용자 사용 가능)
- **요청 (Query Parameters)**
    - `/api/store/products?input=텀블러&cursorId=102`
    - `input` (optional): 검색 키워드. 상품명(name) 또는 설명(description)에 해당 키워드가 포함된 상품 조회
    - `cursorId` (optional): 마지막으로 받은 상품 ID. 커서 기반 페이지네이션을 위한 기준값
- **처리 로직**
    1. **필터링 조건 적용**
        - soft delete 미적용 상품만 조회 (`deleted_at IS NULL`)
        - 숨김/비활성 상태 제외 (`status NOT IN ('HIDDEN', 'INACTIVE', 'DELETED')`)
    2. **검색어(input) 적용**
        - `input` 값이 있을 경우, 상품명(`name`) 또는 설명(`description`)에 해당 문자열이 포함되는 상품만 조회
        - `LIKE '%input%'` 조건을 기반으로 단순 문자열 검색 처리
    3. **커서 기반 페이지네이션 적용**
        - `cursorId`가 주어진 경우, `id < cursorId` 조건 추가
        - `ORDER BY id DESC` 기준으로 일정 개수(`LIMIT 10`) 조회
    4. **상품 정보 구성**
        - 응답에는 다음 필드를 포함함: `id`, `title(name)`, `description`, `imageUrl(image_url)`, `price`, `stock`, `status`
    5. **hasNext/nextCursorId 계산**
        - 조회된 상품 수가 limit보다 작으면 `hasNext = false`
        - 그렇지 않으면 `nextCursorId = 마지막 상품의 id`, `hasNext = true`
- **트랜잭션 처리**
    - 트랜잭션 불필요 (단순 조회)
- **예외 처리**
    - input에 대한 유효성 검사는 별도로 없음 (빈 문자열 포함 허용)
    - cursorId가 숫자가 아니거나 존재하지 않는 경우에도 예외 없이 처리 (조건에서 무시)
- **응답 예시 (요약)**
    - `200 OK`
    - 상품 리스트 및 다음 페이지 커서 정보(`hasNext`, `nextCursorId`) 포함
- **상품 상태 필터링 기준 (**`status`**)**

| 상태값 | 설명 | 목록 조회 노출 여부 |
| --- | --- | --- |
| `AVAILABLE` | 구매 가능 | 노출 |
| `SOLD_OUT` | 품절 | 노출 |
| `COMING_SOON` | 곧 출시 | 노출 |
| `HIDDEN` | 숨김 처리 | 제외 |
| `INACTIVE` | 비활성 상품 | 제외 |
| `DELETED` | 삭제된 상품 | 제외 (deleted_at 기준 soft delete 처리) |

### 타임딜 상품 목록 조회

- **API 명세:**
    - `GET /api/store/products/timedeals`
    - 인증 여부: 불필요 (모든 사용자 대상)
- **응답:**
    - 타임딜 상품 리스트 (dealId, productId, title, description, imageUrl, 할인 전/후 가격, 재고, 타임딜 기간, 상품 상태, 타임딜 상태 등 포함)

### **비즈니스 로직 상세**

1. **조회 조건**
    - `timedeal_policies.deleted_at IS NULL` (soft delete 제외)
    - 현재 시각 기준 `start_time <= NOW()` AND `end_time > NOW()`인 타임딜만 노출
    - 연관 상품 정보는 `products` 테이블에서 조회
    - 상품 상태는 `products.status IN ('AVAILABLE', 'COMING_SOON')`만 허용
    - 상품 soft delete 제외 (`products.deleted_at IS NULL`)
2. **결합 로직**
    - `timedeal_policies.product_id = products.id`로 INNER JOIN
    - JOIN 후 필요한 필드는 아래와 같이 가공하여 응답:
        
        ```text
        {
          "dealId": timeddeal_policies.id,
          "productId": products.id,
          "title": products.name,
          "description": products.description,
          "defaultPrice": products.price,
          "discountedPrice": timeddeal_policies.discounted_price,
          "stock": products.stock,
          "imageUrl": products.image_url,
          "dealStartTime": timeddeal_policies.start_time,
          "dealEndTime": timeddeal_policies.end_time,
          "productStatus": products.status,
          "timeDealStatus": "ONGOING" // 프론트 UX 고정 값
        }
        ```
        
3. **정렬**
    - 기본 정렬: 타임딜 시작일시 오름차순 (`start_time ASC`)
    - 추후 정렬 조건 추가 가능 (예: 할인율 높은 순, 재고 많은 순 등)
4. **페이징**
    - 현재는 전체 리스트 반환
    - ~~추후 성능 이슈나 상품 수 증가 시 `cursorId` 기반 커서 페이지네이션 적용 가능~~ 타임딜 개수가 적어 페이지네이션 적용 가능성 적음
- **트랜잭션 처리**
    - 해당 API는 **단순 조회용**으로 트랜잭션 불필요
    - 단, **데이터 정합성 고려 사항**:
        - 타임딜 정책 수정/삭제 시 캐시/조회 동기화 로직 필요
        - DB 정합성을 유지하기 위해 `product_id`에 외래키 제약은 코드 레벨에서 처리
        - 타임딜 중 상품 품절 시 프론트에서는 `stock = 0` 상품 비노출 처리 가능
- **쿼리 예시 (MySQL)**

```sql
SELECT
    tp.id AS dealId,
    p.id AS productId,
    p.name AS title,
    p.description,
    p.price AS defaultPrice,
    tp.discounted_price AS discountedPrice,
    p.stock,
    p.image_url,
    tp.start_time AS dealStartTime,
    tp.end_time AS dealEndTime,
    p.status AS productStatus
FROM timedeal_policies tp
JOIN products p ON tp.product_id = p.id
WHERE
    tp.deleted_at IS NULL
    AND p.deleted_at IS NULL
    AND p.status IN ('AVAILABLE', 'COMING_SOON')
    AND tp.start_time <= NOW()
    AND tp.end_time > NOW()
ORDER BY tp.start_time ASC;
```

- **추가 고려사항**
    - **성능:** 인덱스 설정 필요
        - `timedeal_policies.start_time`, `end_time`, `deleted_at`
        - `products.id`, `deleted_at`, `status`
    - **보안:** 인증 없이 호출 가능하므로 쿼리 캐싱 또는 결과 캐싱 전략 고려 (e.g. Redis)

## 데이터베이스 스키마 (ERD)

![스크린샷 2025-04-28 오전 8.57.09.png](attachment:25578534-2dc1-495e-bdc9-aa886e165a62:스크린샷_2025-04-28_오전_8.57.09.png)

![스크린샷 2025-04-28 오전 8.57.16.png](attachment:65ef68f7-4709-4050-b2dd-4fec2b2c8c52:스크린샷_2025-04-28_오전_8.57.16.png)

## **사용 기술 (Optional)**

- **Backend:** Java / Spring Boot 3.4.5
- **Database:** MySQL 8.0.41
- **Cache:** Redis 7.x (상품 목록/인기 상품 조회 캐싱)
- **Asynchronous Task Queue:** Spring Batch (타임딜 상태 계산 배치 등)
- **Storage:** AWS S3 (image_url 필드에 저장된 경로는 S3 리소스를 가리킴)
- **Infrastructure:** AWS (EC2, RDS, S3, CloudFront)

# **이외 고려사항들 (Other Considerations) (Optional)**

- **성능:**
    - 일반 상품 조회, 타임딜 상품 조회 API는 사용자 진입률이 높은 화면이므로 응답 속도 목표를 평균 100ms 이내로 설정
    - 타임딜 목록은 시간 조건 기반 정렬이 자주 발생하므로 `timedeal_policies.start_time`, `end_time` 인덱스 필수
    - 커서 기반 페이지네이션으로 확장성을 확보하고, 전체 개수 카운트 쿼리 제거로 성능 최적화
- **데이터 정합성:**
    - 상품 상태(status)가 `DELETED`, `HIDDEN`인 상품은 조회 대상에서 제외
    - 타임딜 정책 삭제(`timedeal_policies.deleted_at`) 처리 시 연관 상품이 여전히 유효하더라도 프론트 노출되지 않도록 WHERE 절에서 필터링
    - 상품 재고는 구매 시점에만 차감되며, 타임딜 중이라고 하여 선점되지 않음
- **확장성:**
    - 상품 테이블에는 구매 수량(`purchase_count`)을 추가하여 베스트 상품, 인기 상품 순위 기반 기능에 활용 가능
    - 타임딜 상태는 현재 쿼리 기반으로 동적으로 계산되나, 사용자 수 증가 시 배치 기반 상태 마킹 로직으로 이관 예정
- **보안:**
    - 상품 조회 API는 인증 없이도 호출 가능하나, Soft Delete 및 상품 상태를 통해 비공개 상품 노출 방지 필터 적용
- **모니터링:**
    - 인기 상품/조회수/클릭 수 집계를 위한 이벤트 기반 로그 수집 (예: Redis, ~~Kafka~~ → ~~Elasticsearch~~ 또는 BigQuery)

# **함께 논의하고 싶은 내용 (Open Questions) (Optional)**

- **타임딜 시작/종료 시 자동 상태 변경을 어떻게 처리할지?**
    - 현재는 쿼리에서 `NOW()` 기준으로 실시간 계산하고 있으나, 트래픽 증가 시 성능 부담 우려
    - 배치 작업을 통해 `timedeal_status` 컬럼을 명시적으로 업데이트하거나, Redis Sorted Set으로 관리하는 방안 고려 필요
- **베스트 상품 캐싱 정책**
    - 구매 수량 기준 인기 상품 조회 API가 자주 호출될 경우, Redis 기반 랭킹 캐시 도입 검토
    - 갱신 주기 및 TTL 설정 기준 필요

# **용어 정의 (Glossary) (Optional)**

- **상품 상태 (Product Status):**
    - `AVAILABLE`: 판매 중
    - `SOLD_OUT`: 재고 없음
    - `HIDDEN`: 숨김 처리 (관리자 설정)
    - `INACTIVE`: 비활성 상태
    - `DELETED`: 삭제된 상품 (soft delete)
    - `COMING_SOON`: 준비 중 (오픈 전 상태)
- **타임딜 상태 (TimeDeal Status)** *(실제 테이블에는 존재하지 않으며, 쿼리 또는 계산식 기반 가상 필드)*:
    - `ONGOING`: 현재 진행 중인 타임딜 (`start_time <= now < end_time`)
    - `UPCOMING`: 시작 전 타임딜 (`now < start_time`)
    - `ENDED`: 종료된 타임딜 (`now >= end_time`)