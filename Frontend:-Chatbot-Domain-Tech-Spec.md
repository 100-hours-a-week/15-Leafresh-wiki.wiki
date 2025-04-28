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
- **도메인 목표**
    - 사용자가 자연스럽게 대화 흐름 속에서 거주 지역, 직장 형태, 관심 챌린지를 선택하고
    - 이를 기반으로 **AI가 맞춤 챌린지를 추천**하여 개인화된 친환경 실천 기회를 제공한다.
    - 텍스트 입력이나 버튼 선택을 통해 직관적인 UX를 유지하며,
    - **챌린지 추천까지 최소한의 행동으로 도달**할 수 있도록 흐름을 단순화한다.
- **핵심 결과**
    1. **거주 지역/직장 형태 선택 흐름 완성**
        
        → 사용자가 쉽게 지역/직장을 선택하고, 이후 챌린지 추천으로 자연스럽게 이어진다.
        
    2. **관심 챌린지 선택 또는 자연어 입력을 통한 추천 지원**
        
        → 선택식 UI와 텍스트 입력을 모두 지원하여 다양한 사용자 니즈에 대응한다.
        
    3. **대화형 UI 최적화 및 오류율 최소화**
        
        → 잘못된 선택, 중복 선택, 입력 오류 등을 최소화하여 매끄러운 대화 경험을 제공한다.
        
- **문제 정의**
    1. **대화 흐름 중 이탈 문제**
        - 기존 챌린지 찾기 방식은 복잡한 방식으로 인해 사용자가 이탈할 가능성이 높음.
    2. **추천 결과의 개인화 부족**
        - 단순한 챌린지 목록 제공이 아니라, 사용자의 기본 정보(거주지/직장 형태/관심 분야)에 맞춘
            
            **정밀 추천**이 이루어져야 사용자 만족도가 높아짐.
            
    3. **입력 방식 다양성 부족**
        - 단순 버튼 클릭만 제공하거나, 텍스트 입력만 강제하는 경우 다양한 사용자 접근 방식을 지원하지 못해 이탈률이 높아짐.
- **가설**
    1. **대화 플로우를 3단계(거주지 → 직장 형태 → 관심사)로 제한**하고,
        
        챌린지 추천까지 도달하는 과정을 간소화하면 사용자의 완료율이 높아질 것이다.
        
    2. **자연어 입력과 선택식 UI를 병행 지원**하면, 다양한 유형의 사용자 요구를 수용하고 만족도를 높일 수 있다.
    3. **AI 기반 추천 로직을 거주 지역/직장 형태/관심사에 매칭시키면** 챌린지 참여율이 향상될 것이다.
    4. **대화 중 오류 상황(네트워크 오류, AI 추천 실패 등)을 명확히 알리고 재시도 플로우를 제공**하면 이탈률이 감소할 것이다.
- **관련 자료**
    - [화면 기획 및 디자인 피그마 링크](https://www.figma.com/design/ATygL6DIqhiBzlJUnSfX5g/Leafresh-%ED%94%BC%EA%B7%B8%EB%A7%88?node-id=7223-21707&t=suv7AmUKyBYbjy4S-1)
    - [백엔드 API 명세서 링크](https://docs.google.com/spreadsheets/d/1fjbgLy26XgWpwD8rlYY179Z9ogdjVgC2CzIwbFQ2C8g/edit?usp=sharing)

# **목표가 아닌 것 (Non-goals)**

- **페이지 분리**
    
    챗봇은 별도의 전용 페이지를 구성하지 않고,
    
    **기존 페이지(메인, 챌린지 등) 위에 플로팅(Overlay) 형태**로 표시된다.
    
    챗봇을 위한 라우팅 추가나 독립적인 페이지 이동은 이번 구축 범위에 포함되지 않는다.
    
- **일반 대화형 챗봇 구축**
    
    본 챗봇은 **일반적인 일상 대화나 자유 채팅 기능**을 제공하지 않는다.
    
    **챌린지 추천을 위한 목적성 대화에 초점**을 맞추며, 감성 대화, 소셜 대화, 잡담 기능 등은 이번 범위에 포함되지 않는다.
    
- **과도한 요청 감지 및 차단**
    
    사용자가 짧은 시간 내 여러 번 챗봇 입력을 보내더라도
    
    **별도로 과도한 요청을 감지하거나 차단하는 로직은 적용하지 않는다.**
    
    챗봇 입력 빈도에 따른 스팸 처리, 쿨다운(cooldown) 제어 기능 등은 추후 서비스 안정성 확보 시 고려한다.
    

# **설계 및 기술 자료 (Architecture and Technical Documentation)**

## **☑️** 유저 플로우

챗봇의 플로우는 매우 단순하게 이루어져 있음

1. **챗봇 외부**
    
    플로팅 챗봇 버튼 → 챗봇
    
2. **챗봇 내부**
    1. 단순 채팅 : 채팅 입력 → 챌린지 추천
    2. 카테고리 선택 : 거주 지역 선택 → 직장 형태 선택 → 관심있는 챌린지 종류 선택 → 챌린지 추천

## **☑️ 주요 페이지 / 컴포넌트 구조**

### **✅ SSR / CSR 적용 범위**

→ 챗봇은 미리 페칭받는 데이터가 없다는 점에서 CSR로 구현됩니다.

### **✅ 주요 컴포넌트 구성**

1. `Chatframe`
    
    
    - 디자인 시안
        
        ![image](https://github.com/user-attachments/assets/4d34cb63-dff9-446e-9764-4f8b75d1de5c)
        
        ![image](https://github.com/user-attachments/assets/bf4f6a01-b165-4fa9-87f1-c92f23bed0f5)
        
    
    - 역할
        1. **대화형 메시지**를 보여주는 프레임 컴포넌트.
        2. **발신자(챗봇 or 유저)** 의 닉네임과 **대답 메시지**를 표시.
        3. 상황에 따라:
            - **선택지(ChatSelection)** 를 노출하거나,
            - **특정 기능 버튼**을 함께 노출할 수 있음.
        
    - Props & Interface
        
        각 상황에 따라 들어가는 데이터 형식
        
        ```tsx
        
        type ChatSelectionOptionType =  {
          label: string;
          value: string;
          onClick: (value: string) => void;       // 선택지 클릭 시 호출
        }
        
        type ChatSelectionItemType = {
          title: string;                        // 선택지 제목
          description?: string;                 // 부가 설명 (optional)
          options: ChatSelectionOptionType[];       // 선택 가능한 옵션 리스트
        }
        
        type ActionButtonType = {
          label: string;
          onClick: () => void;               // 버튼 클릭 시 호출할 함수
        }
        ```
        
        ```tsx
        interface ChatframeProps {
          sender: 'ai' | 'user';        // 메시지를 보낸 주체
          nickname: string;              // 닉네임
          message: string;               // 대화 텍스트
          selections?: ChatSelectionItemType[]; // 여러 개의 ChatSelection을 배열로
          actionButton?: ActionButton;   // 추가 액션 버튼 (optional)
        }
        ```
        
        - sender: 메세지를 보내는 주체로, 챗봇 혹은 유저
        - nickname: 메세지를 보내는 주체의 닉네임
        - message: 메세지 내용
        - selections?: SlideArea 에서 여러개 선택하는 UI인 경우에 대한 각 선택지
        - actionButton?: 특정 버튼을 누를 수 있는 UI인 경우에 버튼 클릭시 실행 함수
    - 내부 상태 & 이벤트 : ❌
    - 에러 처리 / 엣지 케이스
        - selections.length = 0 이거나 아예 selections가 없으면 선택지 영역 숨김.
        - actionButton 이 없으면 버튼 렌더링 X.
        - message가 비어있으면 “메시지를 표시할 수 없습니다.” 기본 문구 표시.
    - 에러 메세지 : ❌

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
    - 사용자 기본 정보 키워드 선택 `POST` : `/api/chatbot/recommendation/base-info`
    - 자유 채팅 입력 `POST` : `/api/chatbot/recommendation/free-text`
- **서버 데이터 캐싱키(Tanstack-Query) → POST 요청에는 관리가 필요하지 않음**
- **캐싱값 업데이트(`invalidateQuries`) 시점  → POST 요청에는 관리가 필요하지 않음**

# **함께 논의하고 싶은 내용 (Open Questions) (Optional)**

- [ ]  채팅에 대한 응답이 얼마나 빠르게 오는지에 대한 관찰 필요 (너무 느리면 양방향 통신 혹은 롱폴링, SSE도 고려)

# **용어 정의 (Glossary) (Optional)**

- **챗봇:** 사용자의 질문에 답하거나 챌린지를 추천해주는 Leafresh 전용 대화형 AI 시스템.
- **챌린지 추천:** 사용자의 거주 지역, 직장 형태, 관심사 등의 입력을 기반으로 최적의 챌린지를 추천하는 기능.
- **챌린지 카테고리:** 챗봇이 추천할 챌린지를 분류하는 기준(제로웨이스트, 플로깅, 에너지 절약 등).