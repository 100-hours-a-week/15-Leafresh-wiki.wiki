# **배경**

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
- URL 기본경로 설정 : 모든 페이지의 기본 경로를 설정
- 도메인 구성
    1. **공통 레이아웃 : 헤더(Hedaer) + 푸터(Footer)**
    
    ![image](https://github.com/user-attachments/assets/35dd595d-1833-413f-bab8-2525aa8da049)
    
    ![image](https://github.com/user-attachments/assets/34c8e415-d142-4491-bf8d-69501acf8f76)
    
    1. **메인 페이지** 
    
    ![image](https://github.com/user-attachments/assets/2a01e67d-2af8-4434-b0a8-89da7140782a)
    
    ![image](https://github.com/user-attachments/assets/4365d977-9f0a-4e1d-aad6-1e75d6c7209e)
    
- **도메인 목표 :** 모든 페이지에서 일관된 사용자 경험(UX)을 제공하고, 로그인 세션 관리 및 인증 상태를 안정적으로 유지하여 서비스 신뢰성을 높이며, 공통 로직 및 레이아웃 개발 생산성을 극대화한다.
- **핵심 결과**
    1. 공통 컴포넌트를 재사용하여 프로젝트 복잡도 감소
    2. 모든 페이지에서 동일하게 수행되는 백그라운드 로직 구체화
    3. 롱폴링 로직의 보안성을 강화하며, 불필요한 요청을 최적화하는 등 로직을 점검한다.
- **문제 정의**
    1. **불일치하는 공통 레이아웃:** 페이지마다 헤더/푸터 구성과 스타일이 미세하게 달라 일관성이 부족하고, 사용자 혼란을 유발한다.
    2. **세션 만료 시 사용자 경험 저하:** 토큰 만료 후 별도 알림 없이 세션이 끊기거나, 갱신 실패로 인해 재로그인을 유도해야 하는 문제가 발생한다.
    3. **실시간 인증 결과 반영 지연:** 개인/단체 챌린지 인증 처리 상태를 빠르게 확인할 수 없어 사용자 피드백 루프가 늦어지고 있다.
    4. **로직 중복과 관리 비용 증가:** 토큰 관리, 회원 정보 조회, 인증 결과 조회가 각 페이지/모듈별로 중복 구현되어 유지보수 비용이 증가하고 있다.
- **가설**
    1. 컴포넌트 아키텍처를 구조화하여, 공통으로 사용되는 영역을 컴포넌트화 하여 복잡성을 낮춘다.
    2. 백그라운드에서 수행되는 로직에 대한 불필요한 반복 수행을 줄인다.
- **관련 자료**
    - [화면 기획 및 디자인 피그마 링크](https://www.figma.com/design/ATygL6DIqhiBzlJUnSfX5g/Leafresh-%ED%94%BC%EA%B7%B8%EB%A7%88?node-id=7223-21707&t=suv7AmUKyBYbjy4S-1)
    - [백엔드 API 명세서 링크](https://docs.google.com/spreadsheets/d/1fjbgLy26XgWpwD8rlYY179Z9ogdjVgC2CzIwbFQ2C8g/edit?usp=sharing)

# **목표가 아닌 것 (Non-goals)**

- **웹 반응형(Responsive Web) 대응**
    
    모바일/PC 화면 크기에 따라 레이아웃을 최적화하는 작업은 이번 공통 도메인 구축 범위에 포함되지 않는다.
    
    현재 상태는 ‘기본 모바일 최적화’ 수준에 머무르며, 전면적인 반응형 대응은 추후 진행합니다.
    

# **설계 및 기술 자료 (Architecture and Technical Documentation)**

## **☑️** 전체 페이지 기본 URL 설정

경로를 정적 고정 데이터로 구성하여, **개발간 경로 설정으로 인한 실수 (휴먼 에러) 방지**

- 기본 도메인 설정
    
    ```tsx
    export const URL_PREFIX = {
      MEMBER: '/member',
      CHALLENGE: '/challenges',
      POST: '/posts',
      STORE: '/store',
    } as const
    ```
    
- 공통
    
    ```tsx
    export const MAIN_URL = {
      ROOT: '/',
    } as const
    ```
    
- 회원
    
    ```tsx
    export const MEMBER_URL = {
      LOGIN: `${PATH_PREFIX.MEMBER}/login`,
      MYPAGE: `${PATH_PREFIX.MEMBER}/mypage`,
      ALARM: `${PATH_PREFIX.MEMBER}/alarm`,
      PROFILE_MODIFY: `${PATH_PREFIX.MEMBER}/profile/modify`,
      CHALLENGES: `${PATH_PREFIX.MEMBER}/challenges`,
      ITEMS: `${PATH_PREFIX.MEMBER}/items`
    } as const
    ```
    
- 챌린지
    
    ```tsx
    export const CHALLENGE_URL = {
      LIST: `${PATH_PREFIX.CHALLENGE}`,
      PERSONAL_DETAIL: (id: number | string) => `${PATH_PREFIX.CHALLENGE}/personal/${id}`,
      GROUP_LIST: `${PATH_PREFIX.CHALLENGE}?category`,
      GROUP_CREATE: `${PATH_PREFIX.CHALLENGE}/group/create`,
      GROUP_DETAIL: (id: number | string) => `${PATH_PREFIX.CHALLENGE}/group/${id}`,
      GROUP_MODIFY: `${PATH_PREFIX.CHALLENGE}/group/modify`,
      PARTICIPATE: `${PATH_PREFIX.CHALLENGE}/participate`,
      PARTICIPATE_DETAIL: (participatedId: number | string) => `${PATH_PREFIX.CHALLENGE}/participate/${participatedId}`,
      PHOTO_RULE: `${PATH_PREFIX.CHALLENGE}/photo`,
    } as const
    ```
    
- 게시글
    
    ```tsx
    export const POST_URL = {
      LIST: `${PATH_PREFIX.POST}`,
      CREATE: `${PATH_PREFIX.POST}/create`,
      DETAIL: (id: number | string) => `${PATH_PREFIX.POST}/${id}`,
      MODIFY: `${PATH_PREFIX.POST}/modify`,
    } as const
    ```
    
- 나뭇잎 상점
    
    ```tsx
    export const STORE_URL = {
    	LIST: `${PATH_PREFIX.STORE}`
    } as const
    ```
    
- 전체 경로
    
    ```tsx
    export const URL = {
    	MAIN : ...MAIN_URL,
      MEMBER : ...MEMBER_URL,
    	CHALLENGE : ...CHALLENGE_URL,
    	POST : ...POST_URL,
    	STORE : ...STORE_URL,
    } as const
    
    ```
    

## **☑️ SSR / CSR 적용 범위**

| URL | SSR / CSR | 설명 |
| --- | --- | --- |
| (Header, 경로 없음) | CSR | 유저의 로그아웃, 회원 탈퇴 기능을 수행하기 위해서 CSR로 구현 |
| (Footer, 경로 없음) | SSR | 유저와의 인트랙션은 Next.js의 Link를 통해 가능한 점을 고려하여, SSR로 구현 |
| / | SSR | 정적 페이지로 SSR로 구성 |

## **☑️ 주요 페이지 / 컴포넌트 구조**

### **✅ 페이지 (Pages)**

1. **공통 레이아웃**
    1. **Header**
        - **주요 기능**
            - 서비스 헤더
            - 페이지 라우팅, 로그인, 회원가입
        - **사용 컴포넌트**
            
            **페이지 전용 컴포넌트 (코드 스필리팅)** 
            
            - Menubar
            - ChoiceList
            
            **공통 컴포넌트 (재사용)**
            
            - Button : 사용자가 지정한 역할을 수행하는 버튼
            - ConfirmModal : 사용자에게 확인(확인 / 취소)을 묻는 컨펌 모달
        - **라우팅**
            - 로고 클릭 → 메인페이지 (`/`)
            - 챌린지 클릭 → 인증 페이지 (`/challenges/participate`)
            - 포스팅 클릭 → 게시글 목록 페이지 (`/posts`)
            - 나뭇잎 상점 클릭 → 나뭇잎 상점 페이지 (`/store`)
            
            **로그인 상태**
            
            - 인증하기 클릭 → 인증 페이지 (`/challenges/participate`)
            - 마이페이지 클릭 → 마이페이지 (`/member/mypage`)
            
            **미로그인 상태**
            
            - 인증하기 클릭 → 로그인 페이지 (`/member/login`)
        - **상태 초기화**
            - 로그아웃 → `authStore` 초기화
            - 회원탈퇴 → `authStore` 초기화
    2. **Footer**
        - **주요 기능**
            - 서비스 푸터
            - 외부 라우팅
        - **사용 컴포넌트**
            
            **페이지 전용 컴포넌트 (코드 스필리팅) : 없음**
            
            **공통 컴포넌트 (재사용)**
            
            - Button : 사용자가 지정한 역할을 수행하는 버튼
        - **라우팅**
            - 카카오채널 문의 → 카카오채널 문의 페이지로 이동
            - 인스타그램 문의 → 인스타그램 문의 페이지로 이동
            - 이용안내 → 이용안내 페이지로 이동
            - 이용약관 → 이용약관 페이지로 이동
            - 서비스안내 → 서비스안내 페이지로 이동
            - 개인정보 처리방침 → 개인정보 처리방침 페이지로 이동
2. **`/`: 메인페이지**
    - **주요 기능**
        - 서비스 소개
    - **사용 컴포넌트**
        
        **페이지 전용 컴포넌트 (코드 스필리팅) : 없음**
        
        **공통 컴포넌트 (재사용)**
        
        - Carousel : 여러 슬라이드를 좌우로 넘기며 볼 수 있는 캐러셀 컴포넌트. 콘텐츠로 어떤 JSX 요소든 들어갈 수 있음
        - Button : 사용자가 지정한 역할을 수행하는 버튼
    - **라우팅**
        - “챌린지 참여하기” 클릭 → 챌린지 목록 페이지 (`/challenges`)

## **☑️ 주요 컴포넌트 구성**

1. Header
    - **Header (부모 컴포넌트)**
        - 역할 : 헤더 컴포넌트
        - 디자인 시안
            
            ![image](https://github.com/user-attachments/assets/d9c2eecf-b6b8-4b40-935e-f4d5a733d1df)
            
        - Props & Interface : ❌
        - 내부 상태 & 이벤트
            
            알람
            
            - `const { value: alarm, toggle: toggleAlarm, setValue: setAlarm } = useToggle()`  : 알림창 토글 상태를 저장하고 사용할 커스텀 훅
            
            메뉴바
            
            - `const { value: menubar, toggle: toggleMenubar, setValue: setMenubar } = useToggle()`  : 메뉴바 토글 상태를 저장하고 사용할 커스텀 훅
        - 에러 처리 / 엣지 케이스
        - 에러 메세지
    - **Menubar**
        - 역할 : 사이트 로고, 유저 레벨, 라우팅 메뉴를 제공하는 토글 내비게이션 바
        - 디자인 시안
            
            ![image](https://github.com/user-attachments/assets/2131d5f6-6880-4c2b-9327-e17a2bb5f0d0)
            
        - Props & Interface
            
            ```tsx
            interface MenubarProps {} // 없음
            ```
            
        - 내부 상태 & 이벤트
            - `HEADER_CHOICES` : 라우팅 경로 라벨과 경로를 포함한 객체
            
            ```tsx
            type HeaderChoiceItemType {
              label: string
              path?: string
            	onClick? : () => void
            }
            
            export const HEADER_CHOICES: HeaderChoiceItemType[] = [
              {
                label: '챌린지',
                path: URL.CHALLENGE.LIST,
              },
              {
                label: '인증하기',
                path: URL.CHALLENGE.PARTICIPATE,
              },
              {
                label: '포스팅',
                path: URL.POST.LIST,
              },
            **  {
                label: '나뭇잎 상점',
                path: URL.STORE.LIST,
              },
              {
                label: '마이페이지',
                path: URL.MEMBER.MYPAGE,
              },
              {
                label: '로그아웃',
                onClick : logoutMutate
              },
              {
                label: '회원탈퇴',
                onClick : unregisterMutate
              },
            ] as const
            ```
            
        - 에러 처리 / 엣지 케이스
            - 헤더는 상단에 고정된다.
            - 헤더 외부를 클릭하면 닫힌다
        - 에러 메세지 : 없음
    - **ChoiceList**
        - 역할 : 메뉴바를 표시하는 컴포넌트
        - 디자인 시안
            
            ![image](https://github.com/user-attachments/assets/5bf6218f-9427-4610-bbdd-450d93bb47a1)
            
        - Props & Interface
            - choiceMenuList : 라우팅 경로 라벨과 경로를 포함한 객체
            
            ```tsx
            interface ChoiceListProps {
              choices: readonly HeaderChoiceItemType[] // as const 받으니까 readonly 추가
            }
            ```
            
        - 내부 상태 & 이벤트
            - `handleChoiceClick (choice: HeaderChoiceItemType)`
                - onClick이 있으면 먼저 호출
                - 이후 path가 있으면 router.push(path)로 이동
        - 에러 처리 / 엣지 케이스
            - `choice.path`가 없고 `onClick`도 없는 경우: 클릭 시 아무 동작 안 일어남
            - Link 클릭 시 onClick이 있으면 반드시 e.preventDefault() 호출해서 기본 이동 막아야 함
            - 이동할 path가 잘못된 경우 (404) → 별도 대응은 router에서 자동 처리
        - 에러 메세지 : 없음
2. Footer
    - **InquiryLinks**
        - 역할 : 서비스 문의 버튼으로 구성
        - 디자인 시안
            
            ![image](https://github.com/user-attachments/assets/b12a109d-6edf-42be-99b4-3adc76e8b72b)
            
        - Props & Interface : ❌
        - 내부 상태 & 이벤트
            - 버튼 클릭 시 외부 링크 새 창으로 이동 (`target=”_blank”`)
            
            ```tsx
            type InquiryLinkType {
              label: string  // 표시 텍스트
              url: string    // 외부 경로
            }
            ```
            
        - 에러 처리 / 엣지 케이스
            - URL이 비어있는 경우 아무런 동작을 하지 않음
            - `target=”_blank”`로 열기 때문에 보안상 `rel=“noopener noreferrer”` 추가
        - 에러 메세지 : ❌
    - **ExternalLinks**
        - 역할 : 약관, 개인정보 처리방침, 서비스소개 등 외부 서비스 링크 제공
        - 디자인 시안
            
            ![image](https://github.com/user-attachments/assets/e68981b6-5445-44fa-adec-00e4e2da2241)
            
        - Props & Interface
            
            ```tsx
            type ExternalLinkType {
              label: string
              url: string    // 외부 경로
            }
            ```
            
        - 내부 상태 & 이벤트
            - 버튼 클릭 시 외부 링크 새 창으로 이동 (`target=”_blank”`)
        - 에러 처리 / 엣지 케이스
            - URL이 비어있는 경우 아무런 동작을 하지 않음
            - `target=”_blank”`로 열기 때문에 보안상 `rel=“noopener noreferrer”` 추가
        - 에러 메세지 : ❌
3. **`/`: 메인페이지  → 정적 페이지로, 코드 스플리팅 없이 하나의 컴포넌트로 구성 예정이며 Props 또한 없다**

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
        
- **호출할 API 목록**
    - 공통 레이아웃
        - 로그아웃 `DELETE` : `/oauth/{provider}/token`
        - 회원 탈퇴 `DELETE` : `/api/members`
        - 회원 정보 조회 `GET` : `/api/members`
        - 토큰 재발급 `POST` : `/auth/token/reissue`
        - 단체 챌린지 인증 결과 조회 (롱폴링) `GET` : `/api/challenges/group/{challengeId}/verification/result`
        - 개인 챌린지 인증 결과 조회 (롱폴링) `GET` : `/api/challenges/personal/{challengeId}/verification/result`
    - 메인 : 없음
- **서버 데이터 캐싱키(Tanstack-Query) 및 `staleTime`, `gcTime`**

| **내용** | **API EndPoint** | **queryKey** | **staleTime** | **gcTime** |
| --- | --- | --- | --- | --- |
| 회원 정보 조회 | /api/members |  |  |  |
| 개인 챌린지 인증 결과 조회 (롱폴링) | /api/challenges/personal/{challengeId}/verification/result | (challengeId) ⇒ [challenges, personal, challengeId, verification, result] | 0  | 1000 * 60 * 5, // 5분 |
| 단체 챌린지 인증 결과 조회 (롱폴링) | /api/challenges/group/{challengeId}/verification/result | (challengeId) ⇒ [challenges, group, challengeId, verification, result] | 0 | 1000 * 60 * 5, // 5분 |
- **캐싱값 업데이트(`invalidateQuries`) 시점**
    
    
    | **내용** | **API EndPoint** | **업데이트 시점** |
    | --- | --- | --- |
    | 회원 정보 조회 | /api/members |  |
    | 개인 챌린지 인증 결과 조회 (롱폴링) | /api/challenges/personal/{challengeId}/verification/result | "개인 챌린지 상세 조회"(링크) 최신화시 같이 업데이트됨 |
    | 단체 챌린지 인증 결과 조회 (롱폴링) | /api/challenges/group/{challengeId}/verification/result | "단체 챌린지 상세 조회"(링크) 최신화시 같이 업데이트됨 |

# **함께 논의하고 싶은 내용 (Open Questions) (Optional)**

- [ ]  Access Token, Refresh Token을 저장 및 업데이트하는 방식과, Next.js 서버를 이용하여 이 과정을 간소화하는 방법
    - next.js 서버에서 토큰 유효시간을 확인해서 만료되었는지 확인할지 여부
    - 확인한다면, 재요청 과정을 언제 수행할지에 대한 고민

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