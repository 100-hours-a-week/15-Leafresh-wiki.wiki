# **배경 (Background)**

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
- **도메인 목표** : 개인 챌린지와 단체 챌린지 기능을 통해 사용자들이 친환경 실천을 도전하고, 결과를 인증하며, 이를 기반으로 지속적인 활동을 이어나가도록 유도하는 것
- **핵심 결과**
    1. 개인/단체 챌린지 생성, 참여, 인증 흐름을 직관적으로 제공
    2. 챌린지 인증 결과를 AI를 활용하며, 롱폴링/SSE 등의 기술을 활용하여 실시간성 강화 및 사용자 피드백 제공
    3. 챌린지 분류(카테고리), 검색, 무한 스크롤 등 UX 최적화를 통해 사용자의 콘텐츠 탐색 경험 향상.
- **문제 정의**
    1. 챌린지 흐름의 복잡성:
        - 개인 챌린지와 단체 챌린지의 흐름이 섞여 사용자 입장에서 구분이 어렵고, 참여/인증 과정이 명확히 연결되지 않음.
    2. 실시간 인증 결과 반영 지연:
        - 인증 제출 후 결과 반영이 느려 사용자가 완료 여부를 즉시 알지 못해 불편함을 느낌 (롱폴링, SSE 활용 필요성 대두).
    3. 카테고리 및 검색 UX 미흡:
        - 챌린지 수가 많아질수록 필터링/검색 기능이 부족해 원하는 챌린지를 찾기 어려워지는 문제 발생 가능성.
    4. 데이터 일관성 이슈:
        - 캐싱 및 invalidate 전략 미흡으로 오래된 데이터가 남거나, 새로고침 없이 데이터 갱신이 원활하지 않은 문제 발생 가능성.
- **가설**
    1. **도전/인증 플로우를 단순화**하고 “나뭇잎”이라는 재화를 제공하면, 사용자 도전 완료율이 증가할 것이다.
    2. **롱폴링과 SSE를** 통해 오래 걸리는 작업의 결과를 알림 형태로 제공하여 사용자 만족도를 향상시킬 수 있다.
    3. 검색 최적화(카테고리, 키워드, 무한스크롤)를 제공하면 사용자 탐색 편의성이 높아지고, 참여 챌린지 수도 증가할 것이다.
    4. **캐싱키 설계 개선**으로 데이터 일관성과 UX를 동시에 확보할 수 있다.
- **관련 자료**
    - [화면 기획 및 디자인 피그마 링크](https://www.figma.com/design/ATygL6DIqhiBzlJUnSfX5g/Leafresh-%ED%94%BC%EA%B7%B8%EB%A7%88?node-id=7223-21707&t=suv7AmUKyBYbjy4S-1)
    - [백엔드 API 명세서 링크](https://docs.google.com/spreadsheets/d/1fjbgLy26XgWpwD8rlYY179Z9ogdjVgC2CzIwbFQ2C8g/edit?usp=sharing)

# **목표가 아닌 것 (Non-goals)**

- **웹 반응형(Responsive Web) 대응**
    
    모바일/PC 화면 크기에 따라 레이아웃을 최적화하는 작업은 이번 공통 도메인 구축 범위에 포함되지 않는다.
    
    현재 상태는 ‘기본 모바일 최적화’ 수준에 머무르며, 전면적인 반응형 대응은 추후 진행합니다.
    
- **챌린지 부적절한 인증 사진 검열**
    
    사용자가 업로드한 인증 사진의 부적절성(예: 욕설, 폭력, 음란물 등)을 자동 검열하거나 관리하는 기능은 이번 범위에 포함되지 않는다.
    
    부적절한 콘텐츠 모니터링 및 필터링은 추후 별도 AI 이미지 분석 시스템 도입 시 고려한다.
    
- **챌린지 블랙리스트 관리**
    
    반복적으로 부적절한 행동을 하는 사용자(예: 챌린지 규칙 위반자)를 블랙리스트로 관리하거나 제재하는 기능은 이번 범위에 포함되지 않는다.
    
    블랙리스트 정책 및 시스템 구축은 서비스 운영 초기 데이터를 수집한 이후, 별도 정책 수립과 함께 추진한다.
    

# **설계 및 기술 자료 (Architecture and Technical Documentation)**

## **☑️** 유저 플로우

- **개인 챌린지**
    
    메인(헤더) → 챌린지 목록 (개인 · 단체) → 개인 챌린지 상세 → 참여 → 인증 (AI 판단) → 참여완료
    
- **단체 챌린지**
    1. 메인(헤더) → 챌린지 목록(개인 · 단체) → 단체 챌린지 목록 페이지 → 단체 챌린지 상세 페이지 → 참여 → 인증 → 참여완료
    2. 메인(헤더) → 마이페이지 → 참여 중인 챌린지 → 인증 현황 → 참여 → 인증 → 참여완료
- **챌린지 수정 · 삭제**
    
    메인(헤더) → 마이페이지 → 생성한 챌린지 → 수정 · 삭제
    
- **인증 확인**
    1. 메인(헤더) → 마이페이지 → 참여 중인 챌린지 → 인증 현황
    2. 메인(헤더) → 알림 확인 페이지 → 알림 확인

## **☑️ 주요 페이지 / 컴포넌트 구조**

### **✅ 페이지 (Pages)**

1. `/challenges` **(챌린지 목록 페이지)**
    - 이벤트 슬라이드 영역 (단체 챌린지 '기타'로 이동)
    - 개인 챌린지 리스트 (썸네일, 제목, 보상, 참여하기)
    - 단체 챌린지 카테고리 (9개 고정, 클릭 시 `/challenges?category`로 이동)
    - 챗봇 플로팅 버튼 (클릭 시 챗봇 컴포넌트 활성화)
2. `/challenges/personal/{id}` **(개인 챌린지 상세 페이지)**
    - 썸네일 / 챌린지 제목 / 설명 / 인증 방식 설명 / 인증 예시 이미지 (클릭 시 확대)
    - 참여 버튼: 로그인 여부에 따라 모달 → 로그인 페이지 or 바로 참여
        - 상태: 인증 중 / 참여 완료일 경우 버튼 비활성화
3. `/challenges?category` **(단체 챌린지 목록 페이지)**
    - 선택된 카테고리 기준 챌린지 필터링
    - 챌린지 카드: 썸네일 / 제목 / 해시태그 (참여 수 / 시작일) 등
    - 챌린지 없을 경우 "챌린지가 없습니다" 텍스트 노출
    - 챌린지 생성 버튼
    - 챌린지 목록 무한 스크롤
    - 검색 기능: 1~20자, 유효성 검증 및 입력 제한
4. `/challenges/group/{id}`**(단체 챌린지 상세 페이지)**
    - 챌린지 제목 / 내용 설명 / 썸네일 / 나뭇잎 보상 / 인증 방식 및 유의사항
    - 참여자 인증 이미지 일부 미리보기(최대 9개) + "더보기" 버튼 → `/challenges/{id}/participate/list`
    - 참여하기 버튼 → 챌린지 인증 사진 촬영 페이지(`/challenges/photo` )로 이동
5. `/challenges/{id}/particiapate/list` **(단체 챌린지 인증 사진 리스트)**
    - 인증 이미지 무한 스크롤 (8개 단위 + Debounce)
    - 이미지 없을 경우 텍스트 "제출된 이미지가 없습니다" 표시
6. `/challenges/group/create` **(단체 챌린지 생성 페이지)**
    - 제목/설명/카테고리 선택/참여 인원 제한
    - 대표 이미지 1장 / 인증 예시 이미지(성공/실패 각각 최소 1장, 최대 5장)
    - 챌린지 내용 유효성 검사
    - 시간 설정: 인증 가능 시간대 + 시작/종료일 지정
    - 생성하기 버튼 클릭 후 검열 후 생성 가능 여부 판별
        - 판별 전까지 버튼에 진행 중이라는 정보 보여주기
7. `/challenges/group/modify` **(단체 챌린지 수정 페이지)**
    - 기존 챌린지 정보 유지
    - 수정 가능 정보
        - 제목/설명/카테고리 선택/참여 인원 제한
        - 대표 이미지 1장 / 인증 예시 이미지(성공/실패 각각 최소 1장, 최대 5장)
        - 시간 설정: 인증 가능 시간대 + 시작/종료일 지정
    - 수정 내용 유효성 검사
8. `/challenges/participate` **(참여 중인 챌린지 페이지)**
    - 현재 진행 중/진행완료 상태인 단체 챌린지 확인 가능
    - 진행 중인 챌린지의 참여율 pregress bar를 통해 확인 가능
    - 버튼을 통해 `/challenges/participate/{participateId}` 로 이동
    - 무한 스크롤(3개 단위)
9. `/challenges/participate/{participateId}` **(챌린지 인증 현황 페이지)**
    - 선택한 챌린지의 현재까지 진행한 챌린지 인증 내용 확인(성공/실패 이미지)
    - 참여하기 버튼 → `/challenges/photo` 로 이동
10. `/challenges/photo` **(챌린지 사진 촬영 및 규약 페이지)**
    - 챌린지 인증 사진 촬영, 텍스트 입력
    - 챌린지 인증 규약 확인
    - 인증하기 버튼 → 챌린지의 상태가 ‘인증 중’으로 바뀜

### **✅ SSR / CSR 적용 범위**

| 페이지 | URL | SSR / CSR | 이유 |
| --- | --- | --- | --- |
| **챌린지 목록**  | `/challenges`  | SSR | 이벤트, 개인 챌린지, 단체 챌린지 모두 데이터를 미리 받아서 설정할 수 있음. |
| **개인 챌린지 상세** | `/challenges/personal/{id}` | SSR | 개인 챌린지 id를 통해 챌린지 정보를 미리 가져올 수 있음 |
| **단체 챌린지 목록** | `/challenges?category` | CSR | 카테고리, 검색값에 따라 정보를 가져오기 때문에, 서버에서 미리 페칭하기보다 클라이언트에서 페칭. |
| **단체 챌린지 상세** | `/challenges/group/{id}` | SSR | 그룹 챌린지 id를 통해 챌린지 정보를 미리 가져올 수 있음 |
| **단체 챌린지 인증 사진 리스트** | `/challenges/{id}/particiapate/list` | SSR  | 특정 챌린지의 인증 사진 정보 리스트를 받아오는 경우이므로, 프리페칭 가능 |
| **단체 챌린지 생성** | `/challenges/group/create` | CSR |  |
| **단체 챌린지 수정** | `/challenges/group/modify` | SSR  + CSR | 챌린지 ID를 토대로 “단체 챌린지 상세” 내용을 가져오기 위해서는 SSR 사용

수정하는 과정에서는 CSR 사용 |
| **참여 중인 챌린지** | `/challenges/participate` | SSR | 특정 유저의 정보를 가져오는 값으로, 쿠키에 들어있는 토큰을 통해 미리 데이터를 가져온다 |
| **챌린지 인증 현황** | `/challenges/participate/{participateId}` | SSR | 특정 유저의 정보를 가져오는 값으로, 쿠키에 들어있는 토큰을 통해 미리 데이터를 가져온다 |
| **챌린지 사진 촬영 및 규약** | `/challenges/photo` | SSR | 정적 데이터로, 서버에서 미리 데이터를 가져온다. |

### **✅ 주요 컴포넌트 구성**

1. 공통 에러 처리
    - `이미지 경로`가 유효하지 않거나 빈 값이면 서비스에서 제공하는 기본 대체 이미지를 표시한다.
2. `/challenges` **(챌린지 목록 페이지) - SSR**
    1. 호출 API별로 SSR로 페칭하는 데이터 종류
        - 이벤트 챌린지 목록 조회 `GET` - `/api/challenges/events`
            - `eventChallenges` : 이벤트 챌린지 데이터 배열
        - 개인 챌린지 목록 조회 `GET` - `/api/challenges/personal`
            - `personalChallenges` : 개인 챌린지 데이터 배열
        - 단체 챌린지 카테고리 목록 조회 `GET` - `/api/challenges/group/categories`
            - `categories`  : 단체 챌린지 카테고리 목록을 담은 배열
    2. `EventChallenge`, `EventChallengeCard`
        
        
        - 디자인 시안
            
            ![image](https://github.com/user-attachments/assets/8a4e86ce-6727-4348-9559-50d0492782b9)
            
        
        - 역할
            1. 메인 페이지에서 “이벤트 챌린지”들을 한눈에 보여주고, 참여를 유도하는 역할
            2. Carousel 슬라이더 형식으로 여러 이벤트를 넘겨볼 수 있도록 제공
            3. SSR 시 서버에서 이벤트 챌린지 목록을 받아 초기 데이터로 렌더링
            
        - Props & Interface
            
            ```tsx
            interface EventChallengeProps {
              eventChallenges: EventChallengeCardType[]
            }
            
            interface EventChallengeCardType {
              id: number
              title: string
              description: string
              imageUrl: string
            }
            ```
            
            - id: 챌린지ID
            - title: 카드에 표시할 이벤트 제목
            - description: 카드에 표시할 간단한 설명
            - imageUrl: 카드에 표시할 썸네일 이미지 URL
        - 내부 상태 & 이벤트 : ❌
        - 에러 처리 / 엣지 케이스 ❌
        - 에러 메세지 : ❌
    3. `PersonalChallenge`, `PersonalChallengeCard`
        
        
        - 디자인 시안
            
            ![image](https://github.com/user-attachments/assets/75f34deb-6d04-45fb-bc01-ed83c6577b90)
            
        
        - 역할
            1. 매일 새롭게 열리는 **개인 챌린지** 목록을 사용자에게 보여준다.
            2. 챌린지별로 참여하기 버튼을 눌러 바로 인증을 시작할 수 있도록 한다.
        
        - Props & Interface
            
            ```tsx
            interface PersonalChallengeProps {
              personalChallenges: PersonalChallengeCardProps[]
            }
            
            interface EventChallengeCardType {
              id: number
              title: string
              description: string
              imageUrl: string
              leafReward : number
            }
            ```
            
            - id: 챌린지ID
            - title: 카드에 표시할 이벤트 제목
            - description: 카드에 표시할 간단한 설명
            - imageUrl: 카드에 표시할 썸네일 이미지 URL
            - leafReward : 카드에 표시할 나뭇잎 보상 개수
        - 내부 상태 & 이벤트 : ❌
        - 에러 처리 / 엣지 케이스: ❌
        - 에러 메세지 : ❌
    4. `GroupChallenge`, `GroupChallengeCard`
        
        
        - 디자인 시안
            
            ![image](https://github.com/user-attachments/assets/07bb74d5-526f-4b68-8151-93ce5f4bf4d9)
            
        
        - 역할
            1. **단체 챌린지 카테고리 목록**을 사용자에게 보여주는 컴포넌트.
            2. 각 카테고리를 클릭하면 해당 카테고리에 속한 단체 챌린지 목록 페이지로 이동한다.
            
        - Props & Interface
            
            ```tsx
            interface GroupChallengeProps {
            	categories: GroupChallengeCardProps[]
            }
            
            interface GroupChallengeCardProps {
              label: string,
              imageUrl: string
            }
            ```
            
            - label: 챌린지ID
            - imageUrl: 카드에 표시할 썸네일 이미지 URL
        - 내부 상태 & 이벤트 ❌
        - 에러 메세지 ❌
3. `/challenges/personal/{id}` **(개인 챌린지 상세 페이지) - SSR**
    1. 호출 API별로 SSR로 페칭하는 데이터 종류
        - 이벤트 챌린지  상세 조회 `GET` - `/api/challenges/personal/{challengeId}`
            - `challengeDetails` : 해당 개인 챌린지 상세 데이터
    2. `ChallengeImage`
        
        
        - 디자인 시안
            
            ![image](https://github.com/user-attachments/assets/0f5497a5-34b8-46ad-b53d-c42a75af557e)
            
        
        - 역할
            1. 단체 챌린지 썸네일 이미지를 표시하는 컴포넌트
            2. 썸네일이 존재하지 않으면 기본 이미지로 대체하여 표시한다
            3. 상단에 BackButton을 함께 배치하여 사용자가 이전 페이지로 돌아갈 수 있도록 한다
            
        - Props & Interface
            
            ```tsx
            interface ChallengeImageProps {
              className? : string
              imageUrl?: string
            }
            ```
            
            - imageUrl : 썸네일 이미지 URL (없으면 기본 이미지 사용)
        - 내부 상태 & 이벤트 : ❌
        - 에러 처리 / 엣지 케이스 : ❌
        - 에러 메세지 : ❌
    3. `ChallengeDetails`
        
        
        - 디자인 시안
            
            ![image](https://github.com/user-attachments/assets/03e54041-104d-4c27-b4b0-0838c37a9546)
            
        
        - 역할
            1. 챌린지의 제목과 설명을 사용자에게 깔끔하게 보여주는 컴포넌트
            2. 챌린지에 대한 기본적인 이해를 제공하여, 참여 의사를 유도한다
        
        - Props & Interface
            
            ```tsx
            interface ChallengeDetailsProps {
              className? : string
              title: string
              description: string
            }
            ```
            
            - title: 해당 챌린지의 제목
            - description: 해당 챌린지의 설명
        - 내부 상태 & 이벤트 : ❌
        - 에러 처리 / 엣지 케이스 : ❌
        - 에러 메세지 : ❌
    4. `ChallengeVerificationInfo`
        
        
        - 디자인 시안
            
            ![image](https://github.com/user-attachments/assets/fcacd464-004f-4c97-b82a-d370fd81b0d2)
            
        
        - 역할
            1. 인증 방법과 규칙을 사용자에게 안내하는 컴포넌트
            2. 인증 성공 조건 및 참여 주기(시간대)를 명확히 보여줘서 사용자 혼란을 방지
        - Props & Interface
            
            ```tsx
            interface ChallengeVerificationInfoProps {
            	  className? : string
                dayOfWeek: string,
                verificationStartTime: string,
                verificationEndTime: string,
                leafReward: number,
            }
            ```
            
            - dayOfWeek: 해당 챌린지 참여 요일
            - verificationStartTime: 해당 챌린지 참여 가능 시각
            - verificationEndTime: 해당 챌린지 종료 시각
            - leafReward: 해당 챌린지 참여 나뭇잎 보상
        - 내부 상태 & 이벤트 : ❌
        - 에러 처리 / 엣지 케이스 : ❌
        - 에러 메세지 : ❌
    5. `ChallengeWarnings`
        
        
        - 디자인 시안
            
            ![image](https://github.com/user-attachments/assets/289c2275-9a38-4abc-89d0-bc9fbc2568e7)
            
        
        - 역할
            1. 사용자가 챌린지 인증을 진행할 때 주의해야 할 사항을 명확하게 안내하는 컴포넌트
            2. 챌린지 실패 방지 및 서비스 이용 정책 준수를 유도
        - Props & Interface : ❌
        - 내부 상태 & 이벤트
            - 개인 챌린지 유의사항 (FE 하드코딩)
                
                ```tsx
                // 데이터 반환 커스텀 훅 사용
                
                const warnings = useGroupChallengeWarnings(”details”);
                ```
                
        - 에러 처리 / 엣지 케이스 : ❌
        - 에러 메세지 : ❌
    
    **슬라이드 형식 데이터 표시**
    
    1. `ChallengeVerificationExamples` , `VerificationImageCard`
        
        
        - 디자인 시안
            
            ![image](https://github.com/user-attachments/assets/12a45046-1fac-4d22-bfda-2d5ce3a6ac6c)
            
        
        - 역할
            1. 사용자가 챌린지 인증을 어떻게 해야 하는지 구체적으로 보여주기 위한 **성공/실패 인증 예시** 제공
            2. 인증 사진 제출 전 사용자가 기준을 명확히 이해하도록 지원
            3. 슬라이드(캐러셀) 형식으로 여러 예시를 자연스럽게 넘기며 확인할 수 있게 구성
        - Props & Interface
            
            예시이미지 카드 타입
            
            ```tsx
            type VerificationImageCardType = {
            	id: number,
              imageUrl: string
              type: 'SUCCESS' | 'FAILURE'
              description: string,
              sequenceNumber : number
            }
            ```
            
            ```tsx
            interface ChallengeVerificationExamplesProps {
              exampleImages: VerificationImageCardType[]
            }
            
            interface VerificationImageCardProps = {
              className? : string,
              exmapleImage : VerificationImageCardType
            }
            ```
            
            - exampleImages :
        - 내부 상태 & 이벤트 : ❌
        - 에러 처리 / 엣지 케이스 : ❌
        - 에러 메세지 : ❌
4. `/challenges?category` **(단체 챌린지 목록 페이지)**
    1. `GroupChallengeList`, `GroupChallengeCard`
        
        
        - 디자인 시안
            
            ![image](https://github.com/user-attachments/assets/8a64ac03-150d-4152-b655-9b4c86c04dba)
            
        
        - 역할
            1. **GroupChallengeList**: 단체 챌린지 목록을 리스트 형태로 정리하고, 무한 스크롤(혹은 “더보기”)로 계속 불러오기
            2. **GroupChallengeCard**: 각 단체 챌린지를 대표하는 카드. 썸네일, 챌린지명, 참여정보를 표시
            3. 사용자로 하여금 원하는 단체 챌린지를 쉽게 탐색하고 참여하도록 유도
            
        - 호출 API
            
            단체 챌린지 목록 조회 (검색 포함) `GET` - `/api/challenges/group` 
            
            - `groupChallengeList` :  검색한 단체 챌린지 목록 리스트
            
            ```tsx
            type GroupChallengeCardType = {
              id: number
              title: string
              imageUrl: string
              leafReward: number
              startDate: string
              endDate: string
              currentParticipantCount: number
            }
            
            const groupChallengeList : GroupChallengeCardType // GET 요청으로 받은 데이터
            ```
            
        - Props & Interface
            
            ```tsx
            // GroupChallengeList 컴포넌트
            interface GroupChallengeListProps {
            }
            
            // GroupChallengeCard 컴포넌트
            interface GroupChallengeCardProps {
              className? : string,
              challenge : GroupChallengeCardType
            }
            ```
            
        - 내부 상태 & 이벤트
            - 각 GroupChallendCard에 대하여, 클릭 시 챌린지`id`를 토대로 단”체 챌린지 상세 페이지” 로 라우팅 (`/challenges/group/{id}`)
        - 에러 처리 / 엣지 케이스
            - 검색값이 없는 경우
                - 검색값 = null → `“{category} 챌린지가 없습니다."`
                - 검색값 ≠ null → `“검색된 챌린지가 없습니다.”`
        - 에러 메세지 : ❌
5. `/challenges/group/{id}`**(단체 챌린지 상세 페이지)**
    
    → 개인 챌린지 상세 페이지와 동일한 UI 구성
    
    → 단, 제공받는 데이터가 다르다.
    
    1. 호출 API별로 SSR로 페칭하는 데이터 종류
        - 단체 챌린지 상세 조회 `GET` : `/api/challenges/group/{challengeId}`
            - `challengeDetails` : 해당 단체 챌린지 상세 데이터
    
    (이하 동일)
    
6. `/challenges/{id}/particiapate/list` **(단체 챌린지 인증 사진 리스트)**
    1. 호출 API별로 SSR로 페칭하는 데이터 종류
        - 특정 단체 챌린지 인증 내역 목록 조회 `GET` : `/api/challenges/group/{challengeId}/verifications`
            - `participationList` : 해당 단체 챌린지 인증 내역
    2. `ChallengeParticipationList` , `ChallengeParticipationCard` 
        
        
        - 디자인 시안
            
            ![image](https://github.com/user-attachments/assets/6deea5e7-a614-4ce7-a76e-87208dffff87)
            
        
        - 역할
            1. **ChallengeParticipationList**: 단체 챌린지에 참여한 사용자들의 인증 목록을 **그리드** 형태로 나열하는 역할
            2. **ChallengeParticipationCard**: 개별 참여자의 인증 사진 + 닉네임을 보여주는 **인증 카드** 역할
            
        - Props & Interface
            
            인증 정보 구성
            
            ```tsx
            type ChallengeParticipationCardType = {
            	id: number,
              nickname: string,
              profileImageUrl: string,
              verificationImageUrl: string,
              description: string,
            }
            ```
            
            인터페이스 
            
            ```tsx
            interface ChallengeParticipationListProps {
            	 participations: ChallengeParticipationCardType[]
            }
            
            interface ChallengeParticipationCardProps {
            	className? : string,
              participation: ChallengeParticipationCardType
            }
            ```
            
        - 내부 상태 & 이벤트 : ❌
        - 에러 처리 / 엣지 케이스 : ❌
        - 에러 메세지 : ❌
7. `/challenges/group/create` **(단체 챌린지 생성 페이지)**
    1. **입력 폼 관리**
        - zod 스키마 정의
            
            ```tsx
            import { z } from 'zod'
            
            export const groupChallengeCreateSchema = z.object({
              title: z.string().min(1, '챌린지 제목을 입력해주세요.'),
              description: z.string().min(1, '챌린지 설명을 입력해주세요.'),
              categoryId: z.number({ invalid_type_error: '카테고리를 선택해주세요.' }),
              maxParticipantCount: z.number({ invalid_type_error: '최대 참여 인원을 선택해주세요.' }),
              thumbnailImageUrl: z.string(),min(1, '썸네일 이미지를 등록해주세요.'),
              startDate: z.date(),
              endDate: z.date(),
              verificationStartTime: z.string().min(1, '인증 가능 시작 시간을 입력해주세요.'),
              verificationEndTime: z.string().min(1, '인증 가능 종료 시간을 입력해주세요.'),
              successExampleImage: z.any().refine(file => file instanceof File, '성공 예시 이미지를 등록해주세요.'),
              failExampleImage: z.any().refine(file => file instanceof File, '실패 예시 이미지를 등록해주세요.'),
            })
            ```
            
        - React Hook Form 세팅
            
            ```tsx
            import { useForm } from 'react-hook-form'
            import { zodResolver } from '@hookform/resolvers/zod'
            import { groupChallengeCreateSchema } from './schema'
            
            export const useGroupChallengeForm = () => {
              return useForm({
                resolver: zodResolver(groupChallengeCreateSchema),
                mode: 'onChange',
                defaultValues: {
                  title: '',
                  description: '',
                  categoryId: undefined,
                  maxParticipantCount: undefined,
                  thumbnailImageUrl: '',
                  startDate: undefined,
                  endDate: undefined,
                  verificationStartTime: '',
                  verificationEndTime: '',
                  successExampleImage: undefined,
                  failExampleImage: undefined,
                },
              })
            }
            ```
            
    2. `InputFrame`
        
        
        - 디자인 시안
            
            ![image](https://github.com/user-attachments/assets/148bee73-0197-4002-9479-d78fad6636cf)
            
        
        - 역할
            1. 개별 입력 필드를 통일된 레이아웃으로 감싸는 **폼 구성 유닛**
            2. 각 필드는 **제목(label)** + **공용 컴포넌트(Input, Textarea 등)** + **helper text(또는 에러 메시지)** 구조로 관리
            3. **React Hook Form**과 **zod**를 연결하여 유효성 검증 및 상태 제어 담당
            
        
        **공용 컴포넌트 구성**
        
        1. Input : 사용자에게 입력을 받는 컴포넌트
        2. Textarea :  사용자에게서 긴글 정보를 입력받기 위한 텍스트 글 영역
        3. Dropdown : 사용자에게 선택지를 펼쳐 보여주고, 특정 항목을 선택할 수 있는 컴포넌트
        4. DatePicker : 시작날짜, 종료날짜를 선택할 수 있는 컴포넌트
        5. TimePicker : 시간, 분을 선택할 수 있는 컴포넌트
        - Props & Interface
            
            ```tsx
            interface InputFrameProps {
              label: string // 필드 제목
              required?: boolean // 필수 입력 여부 (optional)
              errorMessage?: string // 에러 발생 시 표시할 메세지
              children: React.ReactNode // 내부에 들어갈 공용 컴포넌트
            }
            ```
            
        - 내부 상태 & 이벤트
            - 필수 입력 표시(*)는 required가 true일 때만 자동 추가
            - errorMessage가 있을 경우
                - 하단에 에러 메시지 노출
                - 입력창 border 색상 강조 (ex. 빨강)
        - 에러 메세지
            - 이미지 업로드에 실패한 경우 : “이미지 업로드에 실패하였습니다! 다시 시도해주세요.”
            - 이미지 예시 이미지를 업로드하지 않은 경우 : “인증샷 예시 이미지를 업로드해주세요!”
            - 생성하고자 하는 챌린지와 비슷한 챌린지가 존재하는 경우 : “이미 비슷한 챌린지가 존재합니다!”
            - 이벤트 챌린지로 등록하려 했는데 권한이 없는 경우
                - 토큰 만료된 경우 : “로그인 정보 확인 불가”
                - 어드민 권한이 없는 경우 : “이벤트 챌린지 생성 권한이 없습니다”
        - 예시 사용법
            
            ```tsx
            <InputFrame
              label="챌린지 제목"
              required
              errorMessage={errors.title?.message}
            >
              <Input {...register('title')} placeholder="챌린지 제목을 입력하세요" />
            </InputFrame>
            ```
            
    
    ( 중복 컴포넌트, 링크 참고 )
    
    1. [`ChallengeVerificationExamples`](https://www.notion.so/1dfa0c19894d808fbe6eed7d0562213f?pvs=21)
    2. [`VerificationImageCard`](https://www.notion.so/1dfa0c19894d808fbe6eed7d0562213f?pvs=21) 
    3. [`ChallengeWarnings`](https://www.notion.so/1dfa0c19894d808fbe6eed7d0562213f?pvs=21)
8. `/challenges/group/modify` **(단체 챌린지 수정 페이지)**
    
    위 “단체 챌린지 생성 페이지”에서 기존 단체 챌린지 데이터를 불러오는 “단체 챌린지 상세 조회” API의 데이터가 불러와 표시됩니다.
    
    1. 호출 API (SSR)
        - 특정 단체 챌린지 인증 내역 목록 조회 `GET` : `/api/challenges/group/{challengeId}`
            - `challengeDetails` : 해당 단체 챌린지 상세 데이터
            
            해당 데이터로 초기 데이터를 표시합니다.
            
    
9. `/challenges/participate` **(참여 중인 챌린지 페이지)**
    1. `GroupChallengeParticipantList`, `GroupChallengeParticipantCard`
        
        
        - 디자인 시안
            
            ![image](https://github.com/user-attachments/assets/2b39ff28-02ce-4a7f-ba2f-57ba2ca09b07)
            
        
        - 역할
            - GroupChallengeParticipantList : 참여중인 단체 챌린지 목록을 보여주는 리스트 컴포넌트
            - GroupChallengeParticipantCard : 참여중인 개별 챌린지의 카드 컴포넌트
            
        - 호출 API
            
            참여한 단체 챌린지 목록 조회 (인증 페이지) `GET` : `/api/members/challenges/group/participations`
            
        - Props & Interface
            - 각 챌린지 데이터 타입
                
                ```tsx
                type GroupChallengeParticipantType = {
                  id: number;
                  title: string;
                  thumbnailUrl: string;
                  startDate: string; // ISO string
                  endDate: string;   // ISO string
                  achievement: {
                    success: number;
                    total: number;
                  };
                  challengeStatus: 'NOT_STARTED' | 'ONGOING' | 'COMPLETED';
                }
                ```
                
                ```tsx
                interface GroupChallengeParticipantListProps {
                	className? : string,
                	challenges : GroupChallengeParticipantType[]
                }
                
                interface GroupChallengeParticipantCardProps {
                	className? : string,
                  challenge: GroupChallengeParticipantType,
                }
                ```
                
        - 내부 상태 & 이벤트
            - GroupChallengeParticipantCard 클릭 시 “챌린지 인증 현황 페이지”로 이동 (`/challenges/participate/{participateId}`)
        - 에러 처리 / 엣지 케이스
            - 참여 중인 챌린지가 없는 경우 : “참여 중인 챌린지가 없습니다” 표시
            - 참여한 챌린지가 없는 경우 : “침여한 챌린지가 없습니다” 표시
10. `/challenges/participate/{participateId}` **(챌린지 인증 현황 페이지)**
    1. `VerificationImageList`, `VerificationImageCard`
        
        
        - 디자인 시안
            
            ![image](https://github.com/user-attachments/assets/5cc20906-62b1-4d19-94cf-521534682a39)
            
        
        - 역할
            1. `VerificationImageList` : 인증 이미지 목록을 날짜 순서대로 표시하는 컴포넌트
            2. `VerificationImageCard` : 각각의 날짜별 인증 상태(SUCCESS/FAILURE/NONE)와 인증 사진을 보여주는 카드
        
        - 호출 API : 참여한 단체 챌린지 인증 내역을 일별로 확인 `GET` : `/api/members/challenges/group/participations/{challengeId}/verifications`
        - Props & Interface
            - 각  챌린지 인증 데이터 타입
                
                ```tsx
                type GroupChallengeVerficationType = {
                	day: number
                  imageUrl: string | null
                  status: 'SUCCESS' | 'FAILURE' | 'NONE'
                }
                ```
                
                ```tsx
                interface VerificationImageListProps {
                	className? : string,
                	verifications : GroupChallengeVerficationType[]
                }
                
                interface VerificationImageCardProps {
                	className? : string,
                  verification: GroupChallengeVerficationType,
                }
                ```
                
        - 내부 상태 & 이벤트 : ❌
        - 에러 처리 / 엣지 케이스
            - 참여한 인증 이력이 없는 경우 : “침여한 인증 이미지가 없습니다.” 표시
        - 에러 메세지 : ❌
11. `/challenges/photo` **(챌린지 사진 촬영 및 규약 페이지)**
    1. `ShootButton`
        
        
        - 디자인 시안
            
            ![image](https://github.com/user-attachments/assets/1219dfa9-3b71-4f87-a082-992d81de065b)
            
        
        - 역할
        1. 카메라 화면에서 사진을 캡쳐
        2. 캡쳐된 이미지를 S3에 업로드
        
        - **호출 API**
            - S3 Presigned URL 발급 요청 `POST` : `/s3/images/presigned-url`
            - 이미지 업로드 (FE) `PUT` : `/s3/images`
        - Props & Interface
            
            ```tsx
            interface ShootButtonProps {
              onUploadSuccess: (uploadedImageUrl: string) => void
            }
            ```
            
        - 내부 상태 & 이벤트
            - handleImageUpload : 사용자가 선택한 이미지 파일을 Presigned URL로 업로드
        - 에러 처리 / 엣지 케이스
            - 파일 선택하지 않고 닫은 경우 : 이미지 업로드 로직을 수행하지 않음
            - 너무 큰 파일을 (최대 5MB) 업로드한 경우 : “이미지 파일은 5MB 아래로 선택해주세요”
        - 에러 메세지
            - 서버로부터 Presigned-URL을 받아오지 못한 경우 : “이미지 업로드 중 오류가 발생했습니다.”
            - Presigned-URL을 통해서 업로드에 실패한 경우 : “이미지 업로드 중 오류가 발생했습니다.”
    2. `VerificationImageList`, `VerficationImageCard`
        
        
        - 디자인 시안
            
            ![image](https://github.com/user-attachments/assets/9a82bac8-bea5-4d75-964b-664c2a6a63b8)
            
        
        - 역할
        1. `VerificationImageList` : 인증 방법 예시 사진 목록을 표시하는 리스트
        2. `VerificationImageCard` : 각각의 인증 방법 예시 사진(성공/실패)을 표시하는 카드
        
        - 호출 API
            
            단체 챌린지 → **단체** 챌린지 인증 방법 조회 `GET` : `/api/challenges/group/{challengeId}/rules`
            
            개인 챌린지 → **개인** 챌린지 인증 방법 조회 `GET` : `/api/challenges/personal/{challengeId}/rules`
            
        - Props & Interface
            
            인증 방법 카드 데이터 형식
            
            ```tsx
            type VerificationImageType = {
            	id: number,
            	imageUrl: string,
            	description: string,
            	sequenceNumber: number,
            	type: "SUCCESS" | "FAILURE"
            }
            ```
            
            ```tsx
            
            interface VerificationImageListProps {
            	className? : string,
              verifications: VerificationImageType[];
            }
            
            interface VerificationImageCardProps {
            	className? : string,
            	verification : VerificationImageType
            }
            ```
            
        - 내부 상태 & 이벤트 : ❌
        - 에러 처리 / 엣지 케이스  : ❌
        - 에러 메세지  : ❌

## **☑️ API 연동**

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
        
- **페이지별 호출할 API 목록**
    1. **챌린지 목록**
        - 이벤트 챌린지 목록 조회 : `GET` : `/api/challenges/events`
        - 개인 챌린지 목록 조회 : `GET` : `/api/challenges/personal`
        - 단체 챌린지 카테고리 목록 조회 : `GET` : `/api/challenges/group/categories`
    2. **개인 챌린지 상세**
        - 개인 챌린지 상세 조회 `GET` : `/api/challenges/personal/{challengeId}`
        - 개인 챌린지 인증 규약 조회 `GET` :  `/api/challenges/personal/{challengeId}/rules`
    3. **단체 챌린지 목록**
        - 단체 챌린지 목록 조회 (검색 포함) `GET` : `/api/challenges/group`
    4. **단체 챌린지 상세**
        - 단체 챌린지 상세 조회 `GET` : `/api/challenges/group/{challengeId}`
        - S3 Presigned URL 발급 요청 `POST` : `/s3/images/presigned-url`
        - 이미지 업로드 `PUT` : `/s3/images`
    5. **참여 중인 챌린지**
        - 참여한 단체 챌린지 목록 조회 (인증 페이지) `GET` : `/api/members/challenges/group/participations`
    6. **챌린지 인증 현황**
        - 참여한 단체 챌린지 인증 내역을 일별로 확인 `GET` : `/api/members/challenges/group/participations/{challengeId}/verifications`
    7. **단체 챌린지 생성**
        - 단체 챌린지 생성 `POST` : `/api/challenges/group`
        - S3 Presigned URL 발급 요청 `POST` : `/s3/images/presigned-url`
        - 이미지 업로드 `PUT` : `/s3/images`
    8. **챌린지 수정**
        - 단체 챌린지 상세 조회 `GET` : `/api/challenges/group/{challengeId}`
        - 단체 챌린지 수정 `PATCH` : `/api/challenges/group/{challengeId}`
        - S3 Presigned URL 발급 요청 `POST` : `/s3/images/presigned-url`
        - 이미지 업로드 `PUT` : `/s3/images`
    9. **챌린지 인증 현황**
        - 참여한 단체 챌린지 인증 내역을 일별로 확인 `GET` : `/api/members/challenges/group/participations/{challengeId}/verifications`
    10. **생성한 챌린지**
        - 생성한 단체 챌린지 목록 조회 `GET` : `/api/members/challenges/group/creations`
        - 챌린지 삭제 `DELETE` : `/api/challenges/group/{challengeId}`
    11. **사진 촬영 및 규약 확인**
        - 단체 챌린지 : 단체 챌린지 인증 방법 조회 `GET` : `/api/challenges/group/{challengeId}/rules`
        - 개인 챌린지 : 개인 챌린지 인증 방법 조회 `GET` : `/api/challenges/personal/{challengeId}/rules`
        - S3 Presigned URL 발급 요청 `POST` : `/s3/images/presigned-url`
        - 이미지 업로드 `PUT` : `/s3/images`
        - 단체 챌린지 인증 제출 `POST` : `/api/challenges/group/{challengeId}/verifications`
        - 개인 챌린지 인증 제출 `POST` : `/api/challenges/personal/{challengeId}/verifications`
- **서버 데이터 캐싱키(Tanstack-Query) 및 `staleTime`, `gcTime`**
    
    
    | **내용** | **API EndPoint** | **queryKey** | **staleTime** | **gcTime** |
    | --- | --- | --- | --- | --- |
    | 이벤트 챌린지 목록 조회 | /api/challenges/events | [challenges, events] | 1000 * 60 * 60 * 24, // 24시간 | 1000 * 60 * 60 * 24, // 24시간 |
    | 개인 챌린지 목록 조회 | /api/challenges/personal | (dayOfWeek) => [challenges, personal, dayOfWeek] | 1000 * 60 * 60 * 24, // 24시간 | 1000 * 60 * 60 * 24, // 24시간 |
    | 개인 챌린지 상세 조회 | /api/challenges/personal/{challengeId} | (challengeId) ⇒ [challenges, personal, challengeId] | 1000 * 60 * 60 * 24, // 24시간 | 1000 * 60 * 60 * 24, // 24시간 |
    | 개인 챌린지 인증 결과 조회 (롱폴링) |  | (challengeId) ⇒ [challenges, personal, challengeId, verification, result] | 0 | 1000 * 60 * 5, // 5분 |
    | 개인 챌린지 인증 규약 조회 | /api/challenges/personal/{challengeId}/rules | (challengeId) ⇒ [challenges, personal, challengeId, rules] | 1000 * 60 * 60 * 24, // 24시간 | 1000 * 60 * 60 * 24, // 24시간 |
    | 단체 챌린지 카테고리 목록 조회 | /api/challenges/group/categories | [challenges, group, categories] | Infinity | Infinity |
    | 단체 챌린지 목록 조회 (검색 포함) | /api/challenges/group | (category, input) ⇒ [challenges, group, category, input] | 0 | 1000 * 60 * 5, // 5분 |
    | 단체 챌린지 상세 조회 | /api/challenges/group/{challengeId} | (challengeId) ⇒ [challenges, group, challengeId] | 0 | 1000 * 60 * 5, // 5분 |
    | 특정 단체 챌린지 유저 인증 내역 목록 조회 | /api/challenges/group/{challengeId}/verifications | (challengeId) ⇒ [challenges, group, challengeId, verifications] | 0 | 1000 * 60 * 5, // 5분 |
    | 단체 챌린지 인증 규약 조회 | /api/challenges/group/{challengeId}/rules | (challengeId) ⇒ [challenges, group, challengeId, rules] | 0 | 1000 * 60 * 5, // 5분 |
    | 단체 챌린지 인증 결과 조회 (롱폴링) | /api/challenges/group/{challengeId}/verification/result | (challengeId) ⇒ [challenges, group, challengeId, verification, result] | 0 | 1000 * 60 * 5, // 5분 |

- **캐싱값 업데이트(`invalidateQuries`) 시점**
    
    
    | **내용** | **API EndPoint** | 업데이트시점 |
    | --- | --- | --- |
    | 이벤트 챌린지 목록 조회 | /api/challenges/events | 정적 데이터 (관리자가 변동하지 않는 이상 변동 X) |
    | 개인 챌린지 목록 조회 | /api/challenges/personal | 정적 데이터 (관리자가 변동하지 않는 이상 변동 X) |
    | 개인 챌린지 상세 조회 | /api/challenges/personal/{challengeId} | 유저가 개인 챌린지를 참여하는 "참여하기" 버튼 때문에 최신화되어야 함
    
    1. 개인 챌린지 인증 제출 (PENDING_APPROVAL)
    /api/challenges/personal/{challengeId}/verifications
    
    2. 개인 챌린지 인증 결과 조회 (롱폴링) - 인증 결과 도출시 (SUCCESS, FAILURE)
    /api/challenges/personal/{challengeId}/verification/result |
    | 개인 챌린지 인증 결과 조회 (롱폴링) |  | 위의 "개인 챌린지 상세 조회"로 인해 같이 최신화됨 |
    | 개인 챌린지 인증 규약 조회 | /api/challenges/personal/{challengeId}/rules | 정적 데이터 (관리자가 변동하지 않는 이상 변동 X) |
    | 단체 챌린지 카테고리 목록 조회 | /api/challenges/group/categories | 정적 데이터 (관리자가 변동하지 않는 이상 변동 X) |
    | 단체 챌린지 목록 조회 (검색 포함) | /api/challenges/group | 유저가 단체 해당 카테고리의 단체 챌린지를 생성한 경우
    
    1. 단체 챌린지 생성: 생성한 카테고리와 동일한 카테고리인 경우
    /api/challenges/group
    
    2. 단체 챌린지 수정: 수정한 챌린지의 카테고리가 동일한 카테고리인 경우
    /api/challenges/group/{challengeId}
    
    3. 단체 챌린지 삭제: 삭제한 챌린지의 카테고리가 동일한 카테고리인 경우
    /api/challenges/group/{challengeId}
     |
    | 단체 챌린지 상세 조회 | /api/challenges/group/{challengeId} | 유저가 단체 챌린지를 참여하는 "참여하기" 버튼 때문에 최신화되어야 함
    
    1. 단체 챌린지 인증 제출 (PENDING_APPROVAL)
    /api/challenges/group/{challengeId}/verifications
    
    2. 단체 챌린지 인증 결과 조회 (롱폴링) - 인증 결과 도출시 (SUCCESS, FAILURE)
    /api/challenges/group/{challengeId}/verification/result
    
    단체 챌린지 자체를 수정, 삭제하는 경우
    
    3. 단체 챌린지 수정
    /api/challenges/group/{challengeId}
    
    4. 단체 챌린지 삭제
    /api/challenges/group/{challengeId} |
    | 특정 단체 챌린지 유저 인증 내역 목록 조회 | /api/challenges/group/{challengeId}/verifications | 위의 "단체 챌린지 상세 조회"로 인해 같이 최신화됨 |
    | 단체 챌린지 인증 규약 조회 | /api/challenges/group/{challengeId}/rules | 위의 "단체 챌린지 상세 조회"로 인해 같이 최신화됨 |
    | 단체 챌린지 인증 결과 조회 (롱폴링) | /api/challenges/group/{challengeId}/verification/result | 위의 "단체 챌린지 상세 조회"로 인해 같이 최신화됨 |

# **함께 논의하고 싶은 내용 (Open Questions) (Optional)**

- [x]  S3 이미지 업로드 과정에서 고아 이미지 처리 방법

# **용어 정의 (Glossary) (Optional)**

- **챌린지:** 사용자 참여를 유도하는 친환경 실천 과제 (개인/단체)
- **참여:** 사용자가 챌린지를 수행하겠다고 명시적으로 선택하는 행위
- **인증:** 사용자가 사진 등을 제출하여 해당 챌린지를 수행했음을 증명하는 절차
- **이벤트 챌린지:** 특정 시기 또는 이슈에 맞춰 노출되는 관리자 주도 챌린지
- **AI 인증:** 사전에 등록된 성공/실패 예시 이미지 기반으로 판단하는 자동 이미지 분류 시스템

# **~~이외 고려사항들 (Other Considerations) (Optional)~~**

<aside>
💡

**🤔 이 섹션은 왜 필요한가요?**

- 프론트엔드 개발 시 특별히 신경 써야 할 비기능적 요구사항이나 협업 관련 내용을 다룹니다.
- 테스트 전략, UI 일관성 유지 방안, 에러 처리 정책, 로깅/모니터링 계획 등을 포함할 수 있습니다.
</aside>