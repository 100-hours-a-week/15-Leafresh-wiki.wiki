# **배경 (Background)**

- **프로젝트 목표 (Objective):** 사용자에게 안정적이고 즉각적인 상품 구매 경험을 제공하여 구매 전환율을 높이고, 운영 및 오류 대응 효율을 개선한다.
    - **핵심 결과 (Key Result) 1:** 3분기 내 일반/타임딜 상품의 주문 성공률 98% 이상 달성
    - **핵심 결과 (Key Result) 2:** 주문 실패로 인한 고객 문의(CS) 15% 감소 (재고 부족, 포인트 부족 등)
    - **핵심 결과 (Key Result) 3:** 실시간 재고/포인트 처리 로직 안정화 및 구매 이력 100% 누락 없는 저장 보장
- **문제 정의 (Problem):**
    - 실시간 재고 차감과 포인트 차감이 동시에 일어나야 하며, 동시성 문제(race condition)를 방지하지 않으면 중복 구매, 포인트 초과 차감 등이 발생할 수 있음.
    - 타임딜 상품은 유효 시간에 따라 구매 가능 여부가 달라지므로, 시간 기반 조건 검증이 필수적임.
- **가설 (Hypothesis):** 일반 상품과 타임딜 상품 구매를 명확히 구분하여 별도 API로 구현하고, 각 API에 맞는 유효성 검증과 트랜잭션 처리를 적용하면 구매 실패율이 낮아지고 사용자 신뢰 및 만족도가 향상될 것이다.

# **목표가 아닌 것 (Non-goals) (Optional)**

# **설계 및 기술 자료 (Architecture and Technical Documentation)**

## API 명세

### **일반 상품 구매 요청**

- **API 명세**
    - `POST /api/orders/{productId}`
    - 일반 상품 구매를 위한 API로, 타임딜 상품은 제외
- **권한**
    - 로그인한 사용자 (IsAuthenticatedUser)
- **요청 (Request Body)**
    
    ```json
    {
      "quantity": 1
    }
    ```
    
- **처리 로직**
    1. **인증된 사용자 정보 조회**
        - 토큰 기반 인증을 통해 사용자 ID(memberId)를 추출
    2. **상품 조회 및 유효성 검증**
        - `productId`로 `products` 테이블에서 상품 조회
        - 상품 상태가 `AVAILABLE`인지 확인
        - soft delete 상태인지 (`deleted_at IS NULL`) 확인
    3. **재고 확인**
        - 요청 수량만큼 `stock`이 충분한지 검증
        - 부족할 경우 `400 Bad Request`로 `"재고가 없습니다."` 반환
    4. **사용자 보유 포인트(leaf) 확인**
        - 사용자 보유 leaf가 `price * quantity` 이상인지 확인
        - 부족 시 `"나뭇잎이 부족합니다."` 에러 반환
    5. **트랜잭션 처리 (Atomic)**
        - 아래 로직은 하나의 트랜잭션으로 처리
            - `products.stock` → 요청 수량만큼 차감
            - `products.purchase_count` → 요청 수량만큼 증가
            - `members.leaf` → 요청 수량 * 가격 만큼 차감
            - `product_purchases` 테이블에 구매 내역 저장
                - `type = NORMAL`, `product_id`, `member_id`, `price`, `created_at`
    6. **응답 반환**
        - 구매 성공 시 200 OK
        - 응답 바디에 `"remainingLeaf"` 반환
- **트랜잭션 관리:**
    - 상품, 사용자, 구매내역 관련 업데이트는 반드시 **Atomic**하게 처리
    - 실패 시 rollback
    - 동시성 제어는 DB의 row-level lock 또는 Redis 분산락 사용 가능 (대량 트래픽 시 고려)
- **관련 테이블:**
    - `products`: 상품 정보
    - `members`: 사용자 정보 (leaf 차감)
    - `product_purchases`: 구매 내역 기록
- **쿼리 예시 (Pseudocode)**
    
    ```sql
    BEGIN TRANSACTION;
    
    -- 상품 조회 & 재고 확인
    SELECT * FROM products WHERE id = :productId AND deleted_at IS NULL FOR UPDATE;
    
    -- 사용자 leaf 확인
    SELECT leaf FROM members WHERE id = :memberId FOR UPDATE;
    
    -- 구매 내역 삽입
    INSERT INTO product_purchases (member_id, product_id, type, price, created_at)
    VALUES (:memberId, :productId, 'NORMAL', :price, NOW());
    
    -- 재고 및 구매 수량 차감
    UPDATE products SET stock = stock - :quantity, purchase_count = purchase_count + :quantity
    WHERE id = :productId;
    
    -- leaf 차감
    UPDATE members SET leaf = leaf - (:price * :quantity)
    WHERE id = :memberId;
    
    COMMIT;
    ```
    

### 타임딜 상품 구매 요청

- **API 명세:**
    - **POST** `/api/orders/{dealId}`
- **권한:**
    - 로그인한 사용자 (IsAuthenticatedUser)
- **요청 (Request Body):**
    
    ```json
    {
      "quantity": 1
    }
    ```
    
- **필드 설명**
    - `quantity`: 구매 수량 (int, 1 이상)
- **구현 상세**
    - **비즈니스 로직**
        1. **인증 및 기본 검증**
            - 사용자가 로그인 상태인지 확인
            - `dealId`가 유효한지 확인 (존재하지 않거나 삭제된 경우 404)
            - 요청 `quantity`가 1 이상인지 유효성 검증
        2. **타임딜 유효성 검증**
            - `timedeal_policies` 테이블에서 `id = {dealId}`인 행을 조회
            - 타임딜의 시작 시각(`start_time`)과 종료 시각(`end_time`)을 기준으로 현재 시각이 유효한 구매 가능 시간인지 판단
                - 유효하지 않으면 `"현재는 구매할 수 없는 시간입니다."` (400)
            - 해당 타임딜이 연결된 상품 정보 조회 (`products.id = product_id`)
            - 상품의 상태가 `AVAILABLE`인지 확인
                - 아니라면 `"해당 상품을 찾을 수 없습니다."` (400)
            - 상품이 삭제되지 않았는지 (`deleted_at IS NULL`) 확인
        3. **재고 및 나뭇잎 차감 검증**
            - 상품 재고(`products.stock`)가 `quantity` 이상인지 확인
                - 부족하면 `"재고가 없습니다."` (400)
            - 현재 사용자의 보유 나뭇잎 잔고가 할인 가격 * quantity 이상인지 확인
                - 부족하면 `"나뭇잎이 부족합니다."` (400)
        4. **트랜잭션 처리** *(Atomic)*
            - 상품 재고 차감
            - 상품 구매 수량 증가 (`products.purchase_count`)
            - 사용자 나뭇잎 잔고 차감
            - `product_purchases` 테이블에 구매 이력 저장
                - `type`: `TIMEDEAL`
                - `price`: `discounted_price * quantity`
                - `created_at`: 현재 시각
        5. **응답**
            - 구매 성공 시 남은 나뭇잎 반환
            - 구매 실패 시 상황에 맞는 에러 메시지 응답
    - **트랜잭션 처리**
        
        
        | 처리 항목 | 설명 |
        | --- | --- |
        | 상품 재고 차감 | `products.stock = stock - quantity` |
        | 구매 수량 증가 | `products.purchase_count += quantity` |
        | 나뭇잎 차감 | 사용자 나뭇잎 포인트에서 `discounted_price * quantity` 만큼 차감 |
        | 구매 이력 저장 | `product_purchases`에 INSERT (type: TIMEDEAL) |

## 데이터베이스 스키마 (ERD)

![스크린샷 2025-04-28 오후 5.23.28.png](attachment:d0219b7e-2229-457f-8be3-27a818758dc5:스크린샷_2025-04-28_오후_5.23.28.png)

## **사용 기술 (Optional)**

- **Backend:** Java / Spring Boot 3.4.5
- **Database:** MySQL 8.0.41
- **Cache:** Redis 7.x (재고 동시성 처리 및 사용자 세션 캐싱 등 활용)
- **Asynchronous Task Queue:** Spring Async + Redis Pub/Sub (추후 Kafka 확장 가능성 고려)
- **Infrastructure:** AWS (EC2, RDS, S3, CloudWatch 등)
- **결제 연동:** LeafPay 내부 포인트 차감 방식 (향후 PG사 연동 확장 가능성 있음)

# **이외 고려사항들 (Other Considerations) (Optional)**

- **재고 동시성 제어:**
    - 재고 차감 시 동시성 문제를 방지하기 위해 Redis 기반 분산 락 구현 (e.g., Redisson)
    - 트랜잭션 격리 수준 + 선점 락 방식도 고려했지만, 분산 환경 대응을 위해 Redis 우선 도입
- **응답 속도 및 확장성:**
    - 주문 생성/조회 API는 평균 응답 속도 200ms 이하를 목표로 설계
    - ~~DB 인덱싱 (product_id, member_id, created_at 등) 최적화 완료~~
    - product_purchases 테이블은 향후 파티셔닝 고려
- **정합성:**
    - 주문 실패 시 롤백은 명확히 처리되도록 `@Transactional`로 보장
    - 타임딜 유효성 판단은 DB 조회 대신 Redis TTL 기반 처리로 확장 여지 검토
- **보안 및 검증:**
    - 구매 시 사용자 인증 필수 (`@AuthenticationPrincipal`)
    - 가격 위변조 방지 위해 상품 가격은 서버에서 재조회 (Request Body로 받지 않음)
- **통계 / 로그:**
    - 구매 내역은 일별 통계 산출을 위해 purchase_count, created_at을 기준으로 집계
    - 모든 주문 실패 사유는 로그로 수집, 알림 디스코드 연동 예정

# **함께 논의하고 싶은 내용 (Open Questions) (Optional)**

- **타임딜 구매 시점 판단 처리 방식:**
    - 현재는 타임딜 유효 시간(`start_time`, `end_time`)을 요청 시 DB에서 판단
    - 추후 Redis TTL을 활용하여 타임딜 유효 여부를 빠르게 판단하는 구조로 변경할지 논의 필요
- **Leaf 잔고 부족 시 UX 대응:**
    - 구매 실패 메시지를 단순히 '부족합니다'로 보여주는 것 외에, 충전 화면으로 이동할지, 예상 부족분을 보여줄지 기획 논의 필요

# **용어 정의 (Glossary) (Optional)**

| 용어 | 설명 |
| --- | --- |
| 일반 상품 | 일반 구매 가능한 상품으로, 타임딜 정책이 적용되지 않음 |
| 타임딜 상품 | 특정 기간 한정 할인가로 판매되는 상품. 타임딜 정책이 반드시 존재하며, 시작/종료 시각 내에서만 구매 가능 |
| Redis 분산 락 | 동시에 여러 사용자가 재고를 요청하는 상황에서 데이터 정합성을 보장하기 위한 Lock 시스템 |