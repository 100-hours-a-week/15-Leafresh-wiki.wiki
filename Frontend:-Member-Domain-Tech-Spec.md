## **배경 (Background)**

- **아키텍처 개요 (공통)**
    - **언어 : Typescript (v5)**
        - 타입 안전성과 자동완성 지원으로 안정적인 개발
    - **메인 라이브러리 / 프레임워크: Next.js (v15)**
        - App Router 기반 파일 라우팅, SSR/CSR 선택적 활용
    - **스타일링 도구 :** Emotion (11.14.0)
        - 컴포넌트 단위 스타일 분리, 조건부 스타일링 유연성 확보
    - **데이터 패칭 및 캐싱:** TanStack Query (v5.74.3)
        - 인증 이미지 목록, 챌린지 상세 등 서버 데이터 캐싱 및 상태 관리
    - 모듈 번들러 : Turbopack (dev, v2) / Webpack (prod, v5)
        - 개발 시 빠른 번들링, 배포 시 안정적인 최적화
    - 전역 상태 관리 : Zustand (v5.0.3)
        - 경량 전역 상태 관리, 최소한의 코드로 글로벌 상태 유지
    - **UI 라이브러리**
        - **컴포넌트:** Chakra UI (v3.16.0)
            - 접근성(A11y) 고려된 컴포넌트 기반 빠른 UI 구성
        - **아이콘:** LucideIcon (v0.488.0)
            - 직관적이고 깔끔한 아이콘 사용
    - **테스팅 도구**
        - **테스트 러너:** Vitest (v3.1.1)
            - 빠른 유닛 테스트 실행
        - **UI 테스팅:** React-Testing-Library (v16.3.0)
            - 사용자 관점의 컴포넌트 테스트 작성
    - **패키지 관리 도구:** pnpm (v10.8.1)
        - 빠른 설치 속도와 디스크 공간 절약
    - **폼 유효성 관리:** React Hook Form (v7.55.0)
        - 최소 렌더링으로 고성능 폼 상태 관리
    - **스키마 기반 유효성 검사:** Zod (v3.24.3)
        - 타입 안전성을 강화한 폼 입력 검증
    - **기타**
        - **자바스크립트 유틸:** es-toolkit (v1.35.0)
            - 객체, 배열 조작 등 유틸리티 기능 제공
        - **기간 처리 및 시간 포맷팅:** date-fns (v4.1.0)
            - 날짜 연산 및 포맷 변환 최적화
- **도메인 목표 (Objective):**
    
    사용자가 챌린지 참여, 커뮤니티 활동을 위해 개인 정보를 효율적으로 관리하고,나의 기록(프로필, 뱃지, 생성한 챌린지, 상점 구매 내역 등)을 한 눈에 확인할 수 있도록 마이페이지 시스템을 구축한다.
    
- **핵심 결과**
    1. 사용자 피드백 제공
    → 사용자가 활동한 내역을 토대로 피드백을 제공한다.
    2. 사용자 정보 확인
    → 사용자가 원하는 개인 정보를 한눈에 파악할 수 있는 UI를 제공한다.
    3. 원활한 UI
    → 사용자가 원하는 페이지로 자연스럽게 넘어갈 수 있는 UX를 제공한다.
- **관련 자료**
    - [화면 기획 및 디자인 피그마 링크](https://www.figma.com/design/ATygL6DIqhiBzlJUnSfX5g/Leafresh-%ED%94%BC%EA%B7%B8%EB%A7%88?node-id=7223-21707&t=suv7AmUKyBYbjy4S-1)
    - [백엔드 API 명세서 링크](https://docs.google.com/spreadsheets/d/1fjbgLy26XgWpwD8rlYY179Z9ogdjVgC2CzIwbFQ2C8g/edit?usp=sharing)

# **목표가 아닌 것 (Non-goals)**

- **웹 반응형(Responsive Web) 대응**
    
    모바일/PC 화면 크기에 따라 레이아웃을 최적화하는 작업은 이번 공통 도메인 구축 범위에 포함되지 않는다.
    
    현재 상태는 ‘기본 모바일 최적화’ 수준에 머무르며, 전면적인 반응형 대응은 추후 진행합니다.
    
- **이메일 기반 자체 로그인 기능**
    
    별도의 이메일/비밀번호를 통한 **Leafresh 자체 회원가입 및 로그인 기능**은 이번 범위에 포함되지 않는다.
    
    사용자는 **소셜 로그인(OAuth) 기반**으로만 서비스를 이용할 수 있으며, 자체 인증 시스템 구축은 추후 고려할 수 있다.
    

# **설계 및 기술 자료 (Architecture and Technical Documentation)**

## **☑️** 주요 페이지 / 컴포넌트 구조

### **✅** 페이지(pages)

1. **`/login` (로그인 페이지)**
    - 기능: 카카오 로그인, 회원가입
    - 사용 컴포넌트
        - 공용 컴포넌트: `Input`, `Button`, `Toast`
    - 데이터 로딩 시점
        - 회원가입: `/login` → (사용자가 로그인 버튼 클릭) → `GET /oauth/{provider}` api 호출→ 카카로 로그인 페이지 리다이렉트 → `GET /oauth/{provider}/callback` api 호출 → (사용자가 닉네임 입력 후 ‘중복검사’ 버튼 클릭) → `GET /api/members/nickname`  api 호출
    - 라우팅
        - `/member/login`  →로그인 클릭 →  `/`
2. `/member/mypage` **(마이페이지)**
    - 기능 - 사용자 기본 정보(닉네임, 프로필 이미지) 및 활동 이력(획득 뱃지, 이동 메뉴) 확인, 피드백 요청
    - 사용 컴포넌트
        - 공용 컴포넌트: `Button`, `Toast`, `GridBox`
        - 일반 컴포넌트
            - UserProfile - 유저 정보를 보여주는 컴포넌트, 피드백 요청 가능
            - MoveItem - 회원의 다른 페이지로 이동을 위한 컴포넌트
            - MoveList - MoveItem의 프레임
    - 데이터 로딩 시점
        - 페이지 진입 시 `GET /api/members` api 호출
        - 페이지 진입 시 `GET /api/members/badges` api 호출
        - ‘AI 피드백 받기’ 버튼 클릭 시 `GET /api/members/feedback` api 호출
    - 라우팅
        1. `/member/mypage`  - (사용자가 생성한 챌린지 `>` 클릭) → `/member/challenges`
        2. `/member/mypage`  - (사용자가 나뭇잎 상점 구매 목록 `>` 클릭) → `/member/items`
        3. `/member/mypage`  - (사용자가 프로필 수정 `>` 클릭) → `/member/profile/modify`
3. `/member/challenges`  **(생성한 챌린지 목록 페이지)**
    - 기능: 사용자가 생성한 단체 챌린지 목록 조회 및 관리
    - 무한 스크롤: 6개 단위
    - 사용 컴포넌트
        - 공용 컴포넌트: `Toast`, `ConfirmModal`, `GridBox`
        - 일반 컴포넌트: `CreatedChallengeCard`
    - 데이터 로딩 시점
        - 페이지 진입 시 `GET/api/members/challenges/group/creations` api 호출
        - `CreatedChallengeCard` 의 휴지통 아이콘 클릭 시 `DELETE/api/challenges/group/{challengeId}` api 호출
    - 라우팅
        - `/member/challenges`  → (`CreatedChallengeCard` 의 연필 아이콘 클릭) → `/challenges/modify`
4. `/member/profile/modify`  **(프로필 수정 페이지)**
    - 기능: 사용자가 프로필 사진이나 닉네임을 변경
    - 사용 컴포넌트
        - 공용 컴포넌트: `Toast`, `Input`, `Button`
        - 일반 컴포넌트: `ProfileUpload`
    - 데이터 로딩 시점
        - 프로필 이미지 업로드 시  `POST /s3/images/presigned-url` , `PUT /s3/images` api 호출
        - ‘수정하기’ 버튼 클릭 시 `PATCH /api/members` api 호출
    - 라우팅
        - `/member/profile/modify` → ‘수정완료’ 버튼 클릭 → `/member/mypage`
5. `/member/items` **(나뭇잎 상점 구매 목록 페이지)**
    - 기능: 사용자가 구매한 상점 아이템 목록 조회
    - 무한 스크롤: 8개 단위
    - 사용 컴포넌트
        - 공용 컴포넌트: `GridBox`
        - 일반 컴포넌트: `PurchasedItemCard`
    - 데이터 로딩 시점
        - 페이지 진입 시 `GET /api/store/products/me` api 호출
6. `/member/alarm` **(알림 확인 페이지)**
    - 기능: 사용자의 챌린지 인증 결과를 알림으로 확인
    - 무한 스크롤: 6대 단위
    - 사용 컴포넌트
        - 공용 컴포넌트: ❌
        - 일반 컴포넌트: `AlarmList`, `AlarmCard`
    - 데이터 로딩 시점
        - 페이지 진입 시 `GET /api/members/notifications`  api 호출
        - 직후 `PATCH /api/members/notifications` api 호출

### **✅**  SSR / CSR 적용 범위

| **페이지** | URL | SSR / CSR | 이유 |
| --- | --- | --- | --- |
| **로그인** | `/member/login` | CSR |  |
| **마이페이지** | `/member/mypage` | SSR + CSR | 유저 정보를 서버에서 페칭 후 가져오지만, 피드백은 페이지 내에서 페칭할 수 있기 때문에 혼합하여 사용 |
| **생성한 챌린지** | `/member/challenges` | SSR | 유저가 생성한 페이지를 페칭해서 가져옴 |
| **알림 확인** | `/member/alarm` | SSR | 유저 id로 해당 유저의 알림을 페칭해서 가져옴 |
| **프로필 수정** | `/member/profile/modify` | SSR + CSR | 유저 id를 통해 프로필을 가져오기 위해 SSR + 수정하는 과정에서 CSR 사용 |
| **나뭇잎 상점 구매 목록** | `/member/items` | SSR | 상점 물품 프리페칭 후 저닛 |
| **알림 확인** | `/member/alarm` | SSR | 서버에서 알림 정보 프리페칭 후 전시 |

### **✅**  주요 컴포넌트 구성

1. **공통 에러 처리**
    - `이미지 경로`가 유효하지 않거나 빈 값이면 서비스에서 제공하는 기본 대체 이미지를 표시한다.

1. **`/member/mypage` (마이페이지) - SSR + CSR**
    1. `UserProfile`
        
        
        - 디자인 시안
            
            ![image](https://github.com/user-attachments/assets/31ed102c-3919-41e2-a59c-7ec3ae6428dd)
            
        
        - 역할
            1. 마이페이지에서 유저의 정보를 한눈에 보여주고, 피드백을 제공하는 역할
            2. SSR 시 서버에서 유저 정보를 받아 초기 데이터로 렌더링
        
        - Props & Interface
            
            ```tsx
            interface UserProfileProps<F extends (...args: any[]) => void> {
              nickname: string;               // 사용자 닉네임 (필수)
              treeLevel: number;              // 사용자 레벨 (필수)
              treeImageUrl?: string;            // 트리 프로필 이미지 URL (선택)
              feedback?: string;               // AI 피드백 메시지 (선택)
              onButtonClick: F;                // 버튼 클릭 핸들러 (필수)
            }
            ```
            
            - **`nickname` (required)**: 로그인한 사용자의 닉네임
            - **`treeLevel` (required)**: 사용자의 트리 성장 레벨
            - **`treeImageUrl` (required)**: 프로필로 사용할 트리 이미지 URL
            - **`feedback` (optional)**: AI 친환경 피드백 메시지
            - **`onButtonClick` (required)**: 버튼 클릭 시 호출할 콜백 함수
            - 내부 상태 & 이벤트 : ❌
            - 에러 처리 / 엣지 케이스
                - `feedback`이 없는 경우:
                    - 피드백 메시지 영역을 렌더링하지 않고 버튼을 노출합니다.
                - `feedback`이 있는 경우:
                    - 피드백 메시지 영역을 렌더링하고 버튼을 숨깁니다.
                - `treeImageUrl`이 유효하지 않거나 이미지 로드 실패 시:
                    - 기본 대체 이미지를 표시합니다.
            - 에러 메세지 : ❌
            - 예시 코드(Usage)
            
            ```java
            import { UserProfile } from '@/components/UserProfile';
            
            export function MyPageHeader() {
            
              return (
                <UserProfile
                  nickname="에코히어로"
                  treeLevel={5}
                  treeImageUrl="/profile/tree-level-5.png"
                  feedback="오늘도 환경을 지키는 중입니다!"
                />
              );
            }
            
            ```
            
    2. `BadgeCard` 
        
        
        디자인 시안
        
        ![image](https://github.com/user-attachments/assets/bbdfb964-e18f-4fbe-8a21-ad030f4aaafb)
        
        - 역할
        1. 사용자가 활동한 챌린지의 데이터에 따른 뱃지 UI를 보여준다.
        2. SSR 시 서버에서 유저 정보를 받아 초기 데이터로 렌더링
    - props & interface
        
        ```tsx
        interface BadgeCardProps {
          badgeId: number;              // 뱃지 고유 ID (required)
          badgeName: string;            // 뱃지 이름 (required)
          iconUrl?: string;         // 뱃지 아이콘 이미지 URL (optional)
          description: string;    // 뱃지 설명 문구 (optional)
        }
        ```
        
        - **`badgeId` (required)**: 뱃지의 고유 식별자입니다.
        - **`badgeName` (required)**: 뱃지 이름입니다. (예: Water Saver)
        - **`iconUrl` (optional)**: 뱃지 아이콘 이미지 URL입니다.
        - **`description` (required)**: 뱃지에 대한 추가 설명 문구
        - 내부 상태 & 이벤트 : ❌
        - 에러 처리 / 엣지 케이스
            - `iconUrl`이 유효하지 않거나 이미지 로드 실패 시:
                - 기본 뱃지 아이콘으로 대체 표시
            - `description`이 없는 경우:
                - 설명 문구 영역 자체를 렌더링하지 않음 (Optional UI)
        - 에러 메세지 : ❌
        - 예시 코드(Usage)
        
        ```java
        import { BadgeCard } from '@/components/BadgeCard';
        
        export function BadgeSection({ badges }: { badges: BadgeCardProps[] }) {
          return (
            <div>
              {badges.map((badge) => (
                <BadgeCard
                  key={badge.id}
                  id={badge.id}
                  name={badge.name}
                  iconUrl={badge.iconUrl}
                  description={badge.description}
                />
              ))}
            </div>
          );
        }
        
        ```
        

1. `/member/challenges` **(생성한 챌린지 목록 페이지) -** SSR
    - `CreatedChallengeCard`
        - 디자인 시안
            
            ![image](https://github.com/user-attachments/assets/babe69b5-1cc3-403f-9eef-fea969d6942e)
            
        - 역할
        
        사용자가 생성한 챌린지의 기본 정보를 보여주는 카드 컴포넌트
        
        챌린지 제목, 상태(진행 중/종료됨)를 표시하고, 수정 및 삭제 버튼을 통해 챌린지 관리 액션을 제공
        
        - props & interface
            
            ```tsx
            interface CreatedChallengeCardProps {
              id: number;                        // 챌린지 고유 ID (required)
              title: string;                     // 챌린지 제목 (required)
              thumbnailUrl?: string;               // 챌린지 썸네일 이미지 URL (optional)
              startDate: string;                  // 챌린지 시작 날짜 (required)
              isOngoing: boolean;                 // 챌린지 진행 여부 (required)
              onModify: (id: number) => void;      // 수정 버튼 클릭 시 호출되는 함수 (required)
              onDelete: (id: number) => void;      // 삭제 버튼 클릭 시 호출되는 함수 (required)
            }
            
            ```
            
            - **`id` (required)**: 챌린지 고유 식별자
            - **`title` (required)**: 챌린지 제목
            - **`thumbnailUrl` (optional)**: 챌린지 썸네일 이미지 경로
            - **`startDate` (required)**: 챌린지 시작일입
            - **`isOngoing` (required)**: 챌린지가 현재 진행 중인지 여부
            - **`onModify` (required)**: 수정 버튼 클릭 시 호출할 콜백 함수
            - **`onDelete` (required)**: 삭제 버튼 클릭 시 호출할 콜백 함수
            - 내부 상태 : ❌
            - 에러 처리 / 엣지 케이스
                - `thumbnailUrl`이 유효하지 않거나 이미지 로드 실패 시:
                    - 기본 썸네일 이미지(`/default-thumbnail.png`)로 대체 표시
            - 이벤트 헨들러
                - `onModify(id: number)`
                    - 수정 버튼 클릭 시 호출
                    - 수정 페이지 이동 등 외부 액션을 트리거
                - `onDelete(id: number)`
                    - 삭제 버튼 클릭 시 호출
                    - 삭제 API 호출 또는 삭제 모달 표시를 트리거
            - 호출 API
                - DELETE /api/challenges/group/{challengeId} - 생성한 챌린지를 삭제하는 API
            - 에러 메세지 : ❌
            - Story book
                - 기본 카드 렌더링 (제목 + 썸네일 + 태그)
                - `isOngoing = true`인 경우 (진행 중 표시)
                - `isOngoing = false`인 경우 (종료됨 표시)
                - 썸네일 없는 경우 기본 이미지 표시
                - 수정/삭제 버튼 클릭 시 콜백 함수 호출 확인
            - 예시 코드(Usage)
            
            ```java
            import { CreatedChallengeCard } from '@/components/CreatedChallengeCard';
            
            export function CreatedChallengesList({ challenges }: { challenges: CreatedChallengeCardProps[] }) {
              const handleModify = (id: number) => {
                router.push(`/challenges/group/modify?id=${id}`);
              };
            
              const handleDelete = (id: number) => {
            	  //삭제 모달 open
              };
            
              return (
                <div>
                  {challenges.map((challenge) => (
                    <CreatedChallengeCard
                      key={challenge.id}
                      id={challenge.id}
                      title={challenge.title}
                      thumbnailUrl={challenge.thumbnailUrl}
                      startDate={challenge.startDate}
                      isOngoing={challenge.isOngoing}
                      onModify={handleModify}
                      onDelete={handleDelete}
                    />
                  ))}
                </div>
              );
            }
            
            ```
            

1. `/member/items` : **나뭇잎 상점 구매 목록 페이지 - SSR**
    - `ParchasedItemCard`
    
    - 디자인 시안
        
        ![image](https://github.com/user-attachments/assets/ae6b7cc8-acdf-4cbb-903d-db50c237d303)
        
    
    - 역할
        - 사용자가 Leaf Store(나뭇잎 상점)에서 구매한 상품을 보여주는 카드 컴포넌트입니다.
        - 아이템 이미지, 상품명, 구매일, 가격 등의 정보를 표시하며, 상점 활동 기록을 시각화하는 역할을 한다.
    
- props & interface
    
    ```tsx
    interface PurchasedItemCardProps {
      id: number;                  // 구매 아이템 고유 ID (required)
      name: string;                 // 구매 아이템 이름 (required)
      imageUrl: string;             // 구매 아이템 이미지 URL (required)
      purchasedAt: DATE;          // 구매한 날짜 (required)
      leafPrice: number;            // 구매 시 소모한 나뭇잎 포인트 (required)
    }
    ```
    
    - **`id` (required)**: 구매한 아이템 고유 식별자입니다.
    - **`name` (required)**: 구매한 아이템의 이름입니다.
    - **`imageUrl` (required)**: 구매한 아이템 썸네일 이미지 URL입니다.
    - **`purchasedAt` (required)**: 아이템 구매 일시입니다 (`ISO 8601` 포맷 추천).
    - **`leafPrice` (required)**: 구매에 사용된 나뭇잎 포인트 수량입니다.
- 내부 상태 & 이벤트 : ❌
- 에러 처리 / 엣지 케이스
    - `thumbnailUrl`이 유효하지 않거나 이미지 로드 실패 시:
        - 기본 썸네일 이미지(`/default-thumbnail.png`)로 대체 표시
- 이벤트 헨들러 : ❌
- 호출 API : ❌
- 에러 메세지 : ❌
- 예시 코드(Usage)
    
    ```java
    import { PurchasedItemCard } from '@/components/PurchasedItemCard';
    
    export function PurchasedItemsSection({ items }: { items: PurchasedItemCardProps[] }) {
      return (
        <div>
          {items.map((item) => (
            <PurchasedItemCard
              key={item.id}
              id={item.id}
              name={item.name}
              imageUrl={item.imageUrl}
              purchasedAt={item.purchasedAt}
              leafPrice={item.leafPrice}
            />
          ))}
        </div>
      );
    }
    ```
    

1. `/member/alarm` : **알림 확인 페이지 - SSR**
    - `AlarmList`, `AlarmCard`
        
        
        - 디자인 시안
        
        ![image](https://github.com/user-attachments/assets/f0313903-9fb1-4be1-8a59-c3181ef0aa09)
        
        - 역할
            - 사용자에게 도착한 알림(챌린지 인증 결과, 피드백 여부)을 확인시켜주는 역할을 합니다.
            
    - props & interface
        
        ```java
        interface PurchasedItemCardProps {
          id: number;
          title: string;
          content: string;
          createdAt: DATE;
          isRead: boolean;
        }
        ```
        
        - `id`(required): 알림의 고유 식별자
        - `title`(required): 알림의 제목
        - `content`(required): 알림의 내용
        - `createdAt`(required): 알림 생성 시간
        - `isRead`(required): 알림 읽음 여부
    - 내부 상태 & 이벤트 : ❌
    - 에러 처리 / 엣지 케이스: ❌
    - 이벤트 헨들러 : ❌
    - 호출 API : ❌
    - 에러 메세지 : ❌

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
        

### ✅ 호출 API 목록

- `GET /api/members` - 유저 정보 조회
- `GET /api/members/badges` - 뱃지 목록 조회
- `GET /api/members/feedback` - 피드백 요청
- `POST /s3/images/presigned-url` -  프로필 이미지 업로드
- `POST /s3/images` - 프로필 이미지 DB에 업로드
- `PATCH /api/members` - 회원정보 수정
- `GET /api/members/challenges/group/creations` - 생성한 단체 챌린지 목록 조회
- `DELETE /api/challenges/group/{challengeId}` - 챌린지 삭제
- `GET /api/members/products/list` - 상품 구매 내역 조회
- `GET /api/members/notifications` - 알림 조회
- `PATCH /api/members/notifications` - 알림 읽음 처리
- 상태 관리 전략
    - Global State ( `Zustand` )
        - `authstore`  - 유저의 정보를 전역적으로 활용
            
            ```tsx
            interface AuthState {
              id: number | null;              // 로그인한 유저 ID (없으면 null)
              nickname: string;               // 닉네임
              imageUrl: string;                // 프로필 이미지 URL
              setAuthInfo: (id: number, nickname: string, imageUrl: string) => void; // 로그인 시 정보 세팅
              updateProfile: (nickname: string, imageUrl: string) => void;           // 프로필 수정
              clearAuthInfo: () => void;       // 로그아웃 시 정보 초기화
            }
            ```
            
    - **서버 데이터 캐싱키(Tanstack-Query) 및 `staleTime`, `gcTime`**
        
        
        | **내용** | **API EndPoint** | **queryKey** | **staleTime** | **gcTime** |
        | --- | --- | --- | --- | --- |
        | 소셜 로그인 요청 | /oauth/{provider} | provider ⇒ [oauth, provider] | 0, // 즉시 unfresh 취급   | 0 |
        | 소셜 로그인 | /oauth/{provider}/callback | provider ⇒ [oauth, {provider}, callback] | 0, // 즉시 unfresh 취급   | 0 |
        | 닉네임 중복 검사 | /api/members/nickname | nickname ⇒ [member, nickname] | 0, // 즉시 unfresh 취급   | 0 |
        | 회원 정보 조회 | /api/members | userId ⇒ [member, userId, profile] | 0, // 즉시 unfresh 취급   | 1000 * 60 * 5, // 5분 |
        | 프로필 카드 조회 | /api/members/profilecard | userId ⇒ [member, userId, profileCard] | 0, // 즉시 unfresh 취급   | 1000 * 60 * 5, // 5분 |
        | 뱃지 목록 조회 | /api/members/badges | userId ⇒ [member, userId, badges] | 0, // 즉시 unfresh 취급   | 1000 * 60 * 5, // 5분 |
        | 나뭇잎 보유량 조회 | /api/members/leaves | userId ⇒ [member, userId, leaves] | 0, // 즉시 unfresh 취급   | 1000 * 60 * 5, // 5분 |
        | 상품 구매 내역 조회 | /api/members/products/list | userId ⇒ [member, userId, products] | 0, // 즉시 unfresh 취급   | 1000 * 60 * 5, // 5분 |
        | 생성한 단체 챌린지 목록 조회 | /api/members/challenges/group/creations | userId ⇒ [member, userId, challenges, group, creations] | 0, // 즉시 unfresh 취급   | 1000 * 60 * 5, // 5분 |
        | 참여한 단체 챌린지 목록 조회 (인증 페이지) | /api/members/challenges/group/participations | userId ⇒ [member, userId, challenges, group, participations] | 0, // 즉시 unfresh 취급   | 1000 * 60 * 5, // 5분 |
        | 참여한 단체 챌린지 인증 내역을 일별 확인 | /api/members/challenges/group/participations/{challengeId}/verifications | (userId, challengeId) ⇒ [member, userId, challenges, group, participations, challengeId, verficiations] | 0, // 즉시 unfresh 취급   | 1000 * 60 * 5, // 5분a |
        | 피드백 요청 | /api/feedback | userId ⇒ [userId, feedback] | 0, // 즉시 unfresh 취급   | 1000 * 60 * 5, // 5분 |
        | 알림 조회 | /api/notifications | userId ⇒ [userId, notifications] | 0, // 즉시 unfresh 취급   | 1000 * 60 * 5, // 5분 |
    - **캐싱값 업데이트(`invalidateQuries`) 시점**
        
        
        | **내용** | **API EndPoint** | **업데이트시점** |
        | --- | --- | --- |
        | 소셜 로그인 요청 | /oauth/{provider} | X |
        | 소셜 로그인 | /oauth/{provider}/callback | 로그인 후 userId Invalidate |
        | 닉네임 중복 검사 | /api/members/nickname | X |
        | 회원 정보 조회 | /api/members | 유저 정보가 변경되는 경우 (이 경우에는 나뭇잎 획득량에 따른 나무의 변화가 있기 때문에 챌린지 결과까지 포함)
        1. 단체 챌린지 인증 결과 조회 (롱폴링) - 인증 결과 도출시 (SUCCESS, FAILURE)
        /api/challenges/group/{challengeId}/verification/result
        
        2. 개인 챌린지 인증 결과 조회 (롱폴링) - 인증 결과 도출시 (SUCCESS, FAILURE)
        /api/challenges/personal/{challengeId}/verification/result
        
        3. 회원 정보 수정 - /api/members
        
        4. 게시글 최초 작성 -  /api/posts
        
        5. 일일 로그인, 첫 회원가입 - /oauth/{provider}/callback |
        | 프로필 카드 조회 | /api/members/profilecard | 유저의 정보가 바뀌거나 나뭇잎을 획득한 경우, 유저의 뱃지 리스트가 바뀐 경우
        1. 단체 챌린지 인증 결과 조회 (롱폴링) - 인증 결과 도출시 (SUCCESS, FAILURE)
        /api/challenges/group/{challengeId}/verification/result
        (뱃지, 나뭇잎)
        
        2. 개인 챌린지 인증 결과 조회 (롱폴링) - 인증 결과 도출시 (SUCCESS, FAILURE)
        /api/challenges/personal/{challengeId}/verification/result
        (뱃지, 나뭇잎)
        
        3. 회원 정보 변경 - /api/members
        (프로필)
        
        4. 게시글 최초 작성 -  /api/posts
        (나뭇잎)
        
        5.일일 로그인, 첫 회원가입 - /oauth/{provider}/callback
        (나뭇잎) |
        | 뱃지 목록 조회 | /api/members/badges | 뱃지의 정보가 변경되는 경우
        1. 단체 챌린지 인증 결과 조회 (롱폴링) - 인증 결과 도출시 (SUCCESS, FAILURE)
        /api/challenges/group/{challengeId}/verification/result
        
        2. 개인 챌린지 인증 결과 조회 (롱폴링) - 인증 결과 도출시 (SUCCESS, FAILURE)
        /api/challenges/personal/{challengeId}/verification/result |
        | 나뭇잎 보유량 조회 | /api/members/leaves | 나뭇잎을 사용하는 경우
        1. 일반 상품 구매 - /api/orders/{productId}
        
        2. 타임딜 상품 구매 - /api/orders/{dealId}
        //나뭇잎 사용//
        
        3. 단체 챌린지 인증 결과 조회 (롱폴링) - 인증 결과 도출시 (SUCCESS, FAILURE)
        /api/challenges/group/{challengeId}/verification/result
        
        4. 개인 챌린지 인증 결과 조회 (롱폴링) - 인증 결과 도출시 (SUCCESS, FAILURE)
        /api/challenges/personal/{challengeId}/verification/result
        
        5. 게시글 최초 작성 -  /api/posts
        
        6. 일일 로그인, 첫 회원가입 - /oauth/{provider}/callback
        //나뭇잎 획득// |
        | 상품 구매 내역 조회 | /api/members/products/list | 유저가 상품을 구매한 경우
        1. 일반 상품 구매 - /api/orders/{productId}
        2. 타임딜 상품 구매 - /api/orders/{dealId} |
        | 생성한 단체 챌린지 목록 조회 | /api/members/challenges/group/creations | 유저가 생성한 단체 챌린지 목록에 변경이 있는 경우
        1. 단체 챌린지 생성
        /api/challenges/group
        
        2. 단체 챌린지 삭제
        /api/challenges/group/{challengeId}
        
        3. 단체 챌린지 수정 (내용이 변경될 수 있음)
        /api/challenges/group/{challengeId} |
        | 참여한 단체 챌린지 목록 조회 (인증 페이지) | /api/members/challenges/group/participations | 1. 단체 챌린지 참여
        /api/challenges/group/{challengeId}/participations |
        | 참여한 단체 챌린지 인증 내역을 일별 확인 | /api/members/challenges/group/participations/{challengeId}/verifications | 해당 챌린지를 인증한 경우
        1. 단체 챌린지 인증 제출
        /api/challenges/group/{challengeId}/verifications
        
        2. 단체 챌린지 인증 결과 조회 (롱폴링) - 성공/실패 도착한 경우
        /api/challenges/group/{challengeId}/verification/result |
        | 피드백 요청 | /api/feedback | X |
        | 알림 조회 | /api/notifications | 알림을 받는 모든 경우
        1. 단체 챌린지 인증 결과 조회 (롱폴링) - 인증 결과 도출시 (SUCCESS, FAILURE)
        /api/challenges/group/{challengeId}/verification/result
        
        2. 개인 챌린지 인증 결과 조회 (롱폴링) - 인증 결과 도출시 (SUCCESS, FAILURE)
        /api/challenges/personal/{challengeId}/verification/result
        
        3. 피드백 받기에 성공한 경우
        /api/feedback |
        

# **함께 논의하고 싶은 내용 (Open Questions)**

- [x]  롱폴링 알림 처리 방식 (최적화 필요)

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