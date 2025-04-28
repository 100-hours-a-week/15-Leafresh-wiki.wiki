## **배경 (Background)**

- **도메인 목표**
    
    사용자가 챌린지 활동을 통해 얻은 나뭇잎 포인트를 활용하여 다양한 상품을 구매할 수 있도록 **타임딜** 및 **상시 상품 구매** 기능을 제공한다.
    
    실시간 포인트 사용, 재고 차감, 타임딜 이벤트 관리 등을 통해 **지속적인 서비스 참여 유도**와 **몰입도 향상**을 목표로 한다.
    
- **핵심 결과**
    1. 타임딜 시간 동시성 처리
    2. 상품 구매 시 즉각적인 UI 데이터 변환
    3. 타임딜 카운트다운 UI
- **문제 정의 (Problem)**
    1. 기존 포인트 시스템은 적립만 존재하고 활용처가 부족해, 사용자 동기부여가 약했다.
    2. 실시간 포인트 소비 + 상품 구매 경험을 제공할 필요성이 대두되었다.
    3. 타임딜처럼 한정 상품을 활용해, 자연스럽게 서비스 재방문을 유도해야 한다.
- **가설 (Hypothesis)**
    
    나뭇잎 포인트를 활용한 상품 구매와 타임딜 시스템을 구축하면, 사용자 리텐션 및 서비스 재방문율이 유의미하게 상승할 것이다.
    

# **목표가 아닌 것 (Non-goals) (Optional)**

- 오프라인 상품 배송 시스템 구축 (추후 상품 종류 확장 시 검토)
- 복합 결제(포인트 + 현금 병행 결제) 지원 (단일 포인트 결제만)
- 타임딜 복수 상품 동시 진행 (현재는 단일 상품 진행만 고려)

# **설계 및 기술 자료 (Architecture and Technical Documentation)**

## **☑️** 주요 페이지 및 컴포넌트 구조

### **✅** 페이지(pages)

1. `/store`  - 나뭇잎 상점
    - **기능:** 기본 탭: 타임딜 상품 표시, 일반 상점 탭 전환 가능, 상품 구매
    - 무한 스크롤: 일반 상품 탭 - 8개 단위
    - 사용 컴포넌트
        - 공용 컴포넌트: `Input`, `Button`, `Toast`, `ConfirmModal`, `GridBox`
        - 일반 컴포넌트: `EventItemList`, `EventItemCard`, `StoreItemCard`
    - 데이터 로딩 시점
        - 페이지 진입 시 `GET /api/store/products/timedeals`
        - ‘나뭇잎 상점’ 탭 클릭 시 `GET /api/store/products` api 호출
    - 주요 컴포넌트(Components)
        - `EventItemList`, `EventItemCard` - 타임딜 상품과 프레임
            - **개요 (Overview)**
                - **역할:** 나뭇잎 상점 페이지에서 타임딜 상품에 대한 정보를 담은 컴포넌트를 렌더링하고, 타임딜 시간과 상품에 대한 정보를 표기한다.
            - 디자인 시안
                
                ![image](https://github.com/user-attachments/assets/7fa7f371-79ea-4648-902b-e68c6114873d)
                
            - props & interface
                
                ```java
                interface EventItemListProps {
                	cards: EventItemCardProps[]
                }
                
                interface EventItemCardProps {
                  dealId: number
                  productId: number
                  title: string
                  description: string
                  discountedPrice: number
                  stock: number
                  imageUrl?: string
                  dealStartTime: DATE
                  dealEndTime: DATE
                  productStatus: string,
                  status: "onGoing" | "upComing"
                }
                ```
                
                - **`dealId` (required)**: 타임딜 고유 식별자
                - **`productId` (required)**: 상품 고유 식별자
                - **`title` (required)**: 타임딜 상품명
                - **`description` (required)**: 타임딜 상품 설명
                - **`discountedPrice` (required)**: 타임딜 적용 후 할인된 가격
                - **`stock` (required)**: 현재 남은 재고 수
                - **`imageUrl` (optional)**: 상품 썸네일 이미지 URL
                - **`dealStartTime` (required)**: 타임딜 시작 시각
                - **`dealEndTime` (required)**: 타임딜 종료 시각입니다.
                - **`productStatus` (required)**: 상품 활성화 상태
                - **`timeDealStatus` (required)**: 타임딜 상태
            - 예시 코드(Usage)
                
                ```java
                const eventItems: EventItemCardProps[] = [
                    {
                      dealId: 12,
                      productId: 102,
                      title: "제로웨이스트 키트",
                      description: "일상 속 쓰레기 줄이기 실천",
                      discountedPrice: 500,
                      stock: 10,
                      imageUrl: "/products/zerowaste-kit.png",
                      dealStartTime: "2025-04-14T14:00:00",
                      dealEndTime: "2025-04-14T15:00:00",
                      productStatus: "ACTIVE",
                      timeDealStatus: "ONGOING",
                    },
                    {
                      dealId: 13,
                      productId: 103,
                      title: "텀블러 세트",
                      description: "일회용 컵을 줄이는 방법",
                      discountedPrice: 900,
                      stock: 5,
                      imageUrl: "/products/tumbler-set.png",
                      dealStartTime: "2025-04-14T15:00:00",
                      dealEndTime: "2025-04-14T16:00:00",
                      productStatus: "ACTIVE",
                      timeDealStatus: "UPCOMING",
                    },
                  ];
                  
                  return (
                      <EventItemList events={eventItems} onPurchaseClick={handlePurchase} />
                  );
                ```
                
            - 내부 상태 & 이벤트 : ❌
            - 에러 처리 / 엣지 케이스
                - `imageUrl`이 유효하지 않거나 이미지 로드 실패 시:
                    - 기본 상품 이미지로 대체 표시
                - 서버 에러 처리
                    - 클라이언트에서 예외처리한 메시지 표시
            - 호출 api: `POST /api/orders/{dealId}`  - 타임딜 상품 구매
            - 에러 메세지 : ❌
        - `StoreItemCard`  - 일반 상품
            - **개요 (Overview)**
                - **역할:** 나뭇잎 상점 페이지에서 상품에 대한 정보를 담은 컴포넌트를 렌더링하고, 상품에 대한 정보를 표기한다.
            - 디자인 시안
            
            ![image](https://github.com/user-attachments/assets/4908e07f-8238-47e2-9898-ccc39e7ff305)
            
            - props & interface
                
                ```java
                interface StoreItemCardProps {
                  id: number;                // 상품 고유 ID (required)
                  title: string;              // 상품명 (required)
                  description: string;        // 상품 설명 (required)
                  imageUrl?: string;           // 상품 썸네일 이미지 URL (required)
                  price: number;              // 상품 가격 (required)
                  stock: number;              // 상품 재고 수 (required)
                  status: 'AVAILABLE' | 'OUT_OF_STOCK'; // 상품 상태 (required)
                }
                ```
                
                - **`id` (required)**: 상품 고유 식별자
                - **`title` (required)**: 상품명
                - **`description` (required)**: 상품 설명
                - **`imageUrl` (optional)**: 상품 썸네일 이미지 URL
                - **`price` (required)**: 상품 가격
                - **`stock` (required)**: 남은 재고 수
                - **`status` (required)**: 상품 상태(`AVAILABLE`, `OUT_OF_STOCK`)
            - 내부 상태 & 이벤트 : ❌
            - 에러 처리 / 엣지 케이스
                - `imageUrl`이 유효하지 않거나 이미지 로드 실패 시:
                    - 기본 상품 이미지로 대체 표시
                - 서버 에러 처리
                    - 클라이언트에서 예외처리한 메시지 표시
            - 호출 api: `POST /api/orders/{productId}`  - 나뭇잎 상점 상품 구매
            - 에러 메세지 : ❌

### **✅** SSR / CSR 전략

| 페이지 | URL | SSR / CSR | 이유 |
| --- | --- | --- | --- |
| 나뭇잎 상점 | `/store` | SSR +  CSR | 기본적으로 상점의 상품을 서버에서 페칭 후 렌더링 하지만 검색할 경우도 있기 때문에 SSR + CSR |

## **☑️** API 연동

- **API 공통사항**
    - `isLoading` 을 이용하여 데이터 로딩 과정에서 `LoadingIndicator` 표시
    - `isError`를 이용하여 **오류 발생** 시 InfoModal 또는 Toast 알림을 표시한다.
    - `error.message`는 보안상의 이유로 유저에게 보여주지 않고, FE 서비스에서 상황에 맞는 에러 메세지를 보여준다.
    - 공통 형태
        
        ```tsx
        const { data, isLoading, error } = useQuery(queryKey, queryFn, options);
        
        if (isLoading) return <LoadingIndicator />
        if (isError) return <ErrorMessage />
        return <ActualComponent data={data} />
        ```
        
- 호출 API 목록
    - `GET /api/members/leaves` - 나뭇잎 보유량 조회
    - `GET /api/store/products/timedeals` - 타임딜 상품 목록 조회
    - `POST /api/orders/{dealId}` - 타임딜 상품 주문 생성
    - `GET /api/store/products` - 일반 상품 목록 조회 (검색 포함)
    - `POST - /api/orders/{productId}` - 일반 상품 주문 생성

### 상태 관리 전략

- **서버 데이터 캐싱키(Tanstack-Query) 및 `staleTime`, `gcTime`**
    
    
    | **내용** | **API EndPoint** | **queryKey** | **staleTime** | **gcTime** |
    | --- | --- | --- | --- | --- |
    | 타임딜 상품 목록 조회 | /api/store/products/timedeals | [store, products, timedeals] | 0  | 1000 * 60 * 5, // 5분 |
    | 일반 상품 목록 조회
    (검색 가능) | /api/store/products | (input) => [store, products, input] | 0 | 1000 * 60 * 5, // 5분 |
- **캐싱값 업데이트(`invalidateQuries`) 시점**
    
    
    | **내용** | **API EndPoint** | invalidate 시점 |
    | --- | --- | --- |
    | 타임딜 상품 목록 조회 | /api/store/products/timedeals | 타임딜 상품을 구매한 경우
    1. 타임딜 상품 구매 요청 - /api/orders/{dealId} |
    | 일반 상품 목록 조회
    (검색 가능) | /api/store/products | 일반 상품을 구매한 경우
    1. 일반 상품 구매 요청 - /api/orders/{productId} |

# **함께 논의하고 싶은 내용 (Open Questions) (Optional)**

- [ ]  타임딜 상황에서 동시성 처리 방법
- [ ]  타임딜 상황에서 동시 요청 막기 (스로틀링)

# **~~이외 고려사항들 (Other Considerations) (Optional)~~**

<aside>
💡

**🤔 이 섹션은 왜 필요한가요?**

- 프론트엔드 개발 시 특별히 신경 써야 할 비기능적 요구사항이나 협업 관련 내용을 다룹니다.
- 테스트 전략, UI 일관성 유지 방안, 에러 처리 정책, 로깅/모니터링 계획 등을 포함할 수 있습니다.
</aside>

# **~~용어 정의 (Glossary) (Optional)~~**

<aside>
💡

**🤔 이 섹션은 왜 필요한가요?**

</aside>