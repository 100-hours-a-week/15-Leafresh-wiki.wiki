- 언어
    
    **선택지 : Javascript, Typescript**
    
    ## 기술별 특징
    
    | 항목 | JavaScript | TypeScript |
    | --- | --- | --- |
    | 타입 시스템 | 동적 (Dynamic Typing) | 정적 (Static Typing) |
    | 오류 감지 시점 | 런타임 | 컴파일 타임 |
    | 자동완성 지원 | 제한적 | 강력한 자동완성 및 리팩토링 |
    | 학습 난이도 | 낮음 | 보통 (JS 경험자에게 적응 용이) |
    | 유지보수 용이성 | 낮음 | 우수 |
    | 프로젝트 적합도 | 소규모, 단기 프로젝트 | 중/대규모, 협업 중심 프로젝트 |
    
    ---
    
    ## Leafresh에 TypeScript가 더 적합한 이유
    
    ### 1. AI 인증 데이터의 안정적 처리
    
    - 인증 결과와 챗봇의 데이터는 **AI → 백엔드 → 프론트엔드** 흐름으로 전달
    - API 응답 데이터의 구조가 명확해야 하며, TypeScript의 **정적 타입**은 **런타임 오류를 사전에 방지** 가능
    
    ### 2. 복잡한 상태 로직의 타입 안정성 확보
    
    - Redux, Zustand 등 상태 라이브러리와 함께 사용 시 TypeScript의 **interface 기반 모델링**이 코드 안정성 확보에 유리
    
    ### 3. 구조 확장 및 기능 증가에 대비한 타입 명세
    
    - 챗봇, 마이페이지, 커뮤니티 등 기능이 늘어남에 따라 **컴포넌트 간 props 전달, API 응답 구조 변경** 등 리스크 존재
    - TypeScript는 **컴파일 타임에서 타입 오류를 탐지**해 기능 확장 시 신뢰성 제공
    
    ### 4. 협업 효율성 및 문서화 효과
    
    - Leafresh는 **팀 프로젝트**로, 명확한 인터페이스/타입 설계가 필수
    - TypeScript는 코드 자체가 **자동 문서화된 설계서 역할**을 하여 팀원 간 협업 품질을 높임
    
    ---
    
    ## 잠재적 단점 및 대응 방안
    
    | 단점 | 대응 방안 |
    | --- | --- |
    | 러닝 커브 | JS 경험자 기준 빠른 전환 가능, 공식 문서를 통한 학습 가능 |
    | 개발 초기 속도 저하 | 초기 설정 후, 자동완성 및 리팩토링 속도 향상으로 장기적 생산성 확보 |
    
    ---
    
    ## 최종 비교 요약
    
    | 기준 | JavaScript | TypeScript |
    | --- | --- | --- |
    | 빠른 프로토타이핑 | 우수 | 약간 느림 |
    | 협업/유지보수 | 제한적 | **매우 우수** |
    | 코드 안전성 | 낮음 | **정적 타입 보호로 안전** |
    | 확장성 | 제한적 | **대형 구조에 적합** |
    | 디버깅 | 런타임 오류 | **사전 오류 탐지 가능** |
    
    ---
    
    ## 결론
    
    Leafresh는 챌린지 인증, 커뮤니티, AI 등 **다양하고 복합적인 기능이 포함된 서비스**
    
    이러한 환경에서는 **코드 안정성, 협업 효율성, 기능 확장성**이 핵심 요구사항
    
    > TypeScript는 이러한 요구를 가장 잘 만족시키는 언어 선택지이므로 TypeScript를 프론트엔드 주요 언어로 채택하였다.
    > 
    
    ### TypeScript 버전 - 5.4.5
    
    - 안정화가 된 가장 최신 버전의 TypeScript
    - NextJs 14.x 버전 이상부터 TypeScript 5.x 버전 이상을 요구
    - 이전 버전들보다 개선된 타입 추론 기능
        - 5.4.4에서 발생한 오류들을 5.4.5에서 개선
    - 5.5 부터의 버전은 기능 향상을 위한 실험적인 도입으로 인해 불안정한 상태(불안정성 보고됨) → 오류 발생 가능성 존재
    → TypeScript 5.5 이상에서는 5.0 이전의 버전까지 사용하던 옵션이 사용되지 않음
    → 그러나 5.4 버전까지는 사용할 수 있기 때문에 라이브러리를 사용할 시 새로운 옵션의 도입으로 인한 충돌이 발생하지 않음
    
    각 스택별 요구하는 **Typescript** 버전
    
    | **분류** | **라이브러리** | **버전** | **요구 TS 버전** | v5.4.5 만족 여부 |
    | --- | --- | --- | --- | --- |
    | 메인 프레임워크 | **Next.js** | 15.3 | **≥ 5.0.0** | ✅ |
    | 스타일링 | **Emotion** | 11.x | ≥ 4.5 이상 | ✅ |
    | 데이터 캐싱 | **TanStack Query** | 5.x | ≥ 4.7 이상 권장 | ✅ |
    | 번들러 | **Webpack** (prod) | 5 | ≥ 4.5 | ✅ |
    | 〃 | **Turbopack** (dev) | v2 (Next 내부) | 내부적으로 TS 5.x 요구 | ✅ |
    | 컴포넌트 | **Chakra UI** | 3.x | ≥ 4.5 이상 | ✅ |
    | 아이콘 | **LucideIcon** | 0.x | ≥ 4.9 이상 | ✅ |
    | 테스팅 | **Vitest** | 1.x | ≥ 4.7 이상 | ✅ |
    | 〃 | **React Testing Library** | 16.x | ≥ 4.4 | ✅ |
    | 패키지 매니저 | **pnpm** | 10.x | - | ✅ |
    | 유틸 | **es-toolkit** | 1.x | ≥ 4.7 이상 | ✅ |
    | 날짜 처리 | **date-fns** | 4.x | ≥ 4.8 이상 | ✅ |
    | RHF | **React Hook Form** | 7.x | ≥ 4.8 이상 | ✅ |
    | 스키마 유효성 | **Zod** | 3.x | ≥ 4.9 이상 권장 | ✅ |
    | 전역 상태 | **Zustand** | 5.x | ≥ 4.8 이상 권장 | ✅ |
    
- 메인 라이브러리 / 프레임워크
    
    **선택지 : React.js, Vue.js, Angular, Next.js**
    
    ## 기술별 특징
    
    | 기술 | 특징 | 비고 |
    | --- | --- | --- |
    | **React.js** | CSR 기반, 유연함 | SEO, SSR 기능은 직접 구성 필요 |
    | **Next.js** | SSR, SSG, CSR 혼합 가능, SEO 우수 | React 기반, 학습 곡선 낮음 |
    | **Vue.js** | 쉬운 문법, 빠른 개발 | SSR 기능은 Nuxt.js에서 제공 |
    | **Angular** | 완성형 프레임워크, 구조화 강함 | 러닝 커브 높고 과도한 설정 |
    
    ---
    
    ## Next.js 선택 이유
    
    ### 1. SSR 기반 인증 결과 처리
    
    - 챌린지 AI 인증 결과는 **초기 로딩 시점에서 개인화된 데이터 제공이 중요** → SSR 적합
    - 단체 챌린지 상세 정보, 인증 피드백 등 → **맞춤형 렌더링** 필요
    - 이후 상호작용은 CSR 방식으로 효율 보완 가능
    
    ### 2. SEO가 중요한 커뮤니티 컨텐츠
    
    - 환경 커뮤니티 게시글은 **외부 유입** 유도가 필요
        
        → 환경이라는 주제 특성 상 검색 최적화로 유도
        
    - Next.js는 **기본 SSR/SSG 지원**으로 SEO에 유리
    
    ### 3. 이미지 최적화 (챌린지 인증 등)
    
    - 챌린지와 게시글 인증, 작성, 확인 시에 많은 이미지를 사용하기 때문에 이미지 최적화가 필요함
    - `next/image` 사용:
        - 이미지 성능 최적화 내장 → 별도 설정 불필요
        - 장치의 크기에 맞춘 적절한 이미지 사이즈와 최신 이미지 포맷 지원
        - Web Vitals의 CLS 발생을 방지
        - 레이지 로드를 기본적으로 사용하고 있기 때문에, 뷰포트에 노출됐을 때 이미지 로드. 선택적으로 블러링 처리한 이미지를 먼저 노출하는 기능
        - 이미지 리사이징. 외부 이미지도 리사이징 가능
        - `next/image`의 최적화 과정
            1. 이미지 요청이 들어오면 이미지 최적화를 위한 폴더 생성
            2. 해당 이미지를 최적화 모듈을 이용해 최적화해서 캐싱
            3. 동일한 요청이 들어오면 캐시로서 재사용 → 때문에 최초 요청 시에는 시간(최적화)이 걸릴 수 있음
            
    
    ### 4. 다양한 렌더링 방식 혼합 가능
    
    - **소개 페이지, 정책 페이지** → SSG로 빠른 정적 제공
    - **챗봇, 프로필 등 사용자 상호작용 요소** → SSR + CSR 조합 가능
    - 기능별 렌더링 전략 최적화 가능
    
    ### 5. 협업에 적합한 구조화된 라우팅
    
    - App Router 방식
    - 디렉토리 기반 코드 분리 → **팀 협업 및 유지보수 용이**
    
    ---
    
    ## 비교 요약
    
    | 항목 | React.js | **Next.js** | Vue.js | Angular |
    | --- | --- | --- | --- | --- |
    | SEO 대응 | 약함 | **우수** | 약함 | 보통 |
    | SSR 지원 | 직접 구현 | **기본 지원** | (Nuxt 필요) | 제한적 |
    | 이미지 최적화 | 외부 필요 | **내장 (`next/image`)** | 별도 설정 | 직접 구성 |
    | 라우팅 방식 | 수동 | **파일 기반** | Router 필요 | 내장 라우터 |
    | 학습 난이도 | 중 | 중 | 하 | 높음 |
    | 협업 구조화 | 자유도 높음 | **정형화** | 자유도 높음 | 정형화 |
    
    ---
    
    ## 리스크 및 대응 방안
    
    | 리스크 | 대응 방안 |
    | --- | --- |
    | CSR/SSR 혼합 개념 혼란 | 초기 개발 가이드 및 문서화 제공 |
    | 학습 곡선 (React 경험자 기준) | 공식 문서를 통한 학습 |
    | 서버리스 함수의 실행 시간, 상태 저장 제한 등으로 복잡한 인증/AI 처리에는 제약 | 인증/AI 기능은 전용 백엔드(SB) 에서 처리, 서버리스는 짧은 실행 시간, 상태 저장 불가 등 제약 있음 |
    
    ---
    
    ## 결론
    
    Next.js는 Leafresh 프로젝트의 핵심 요구사항인 ****SEO, SSR, 이미지 최적화, 정적 페이지 지원, 팀 협업 효율성 측면에서 가장 이상적인 선택지라고 판단
    
    > 다양한 렌더링 방식이 필요한 본 프로젝트 특성 상, **React.js 단독보다는 Next.js가 더 효율적이고 확장성 높은 선택이라고 판단**
    > 
    
    ### Next.js 버전 - 15.3
    
    - turboapck 사용을 통한 빌드 속도 대폭 향상
    → dev 빌드 과정에서 사용 시 매우 빠른 반응속도 제공, 이전 버전과 비교해서 CSS-in-JS의 지원 향상(emotion), `.env`  환경 변수 적용 버그 해결
    - Turbopack 안정화와 빌드 메모리 사용량 감소로 인해 서버 실행 시 초기 컴파일 속도와 코드 업데이트 속도가 향상됨(성능 개선)
    - 새로운 훅(client instrumentation hook, **Navigation Hooks**) 추가
    →클라이언트 측의 라우팅 효과적으로 제어 가능, 코드 모니터링 성능 향상
    ex) `onNavigate`, `useLinkStatus`
    - `headers()`, `cookies()`, `searchParams`, `params` 등의 api가 v14 이하에서는 동기 방식, v15부터는 비동기 방식 → 필요한 순간에만 요청함으로써 리소스 낭비 감소
- 스타일링 도구
    
    **선택지 : Tailwindcss, Emotion, styled-components, Sass, Vanilla Extract**
    
    ## CSS-In-JS vs CSS-In-CSS
    
    CSS-In-JS는 자바스크립트 파일에 스타일링 효과인 css를 포함시키는 방법입니다.
    
    CSS-In-CSS는 별도의 스타일링 파일인 `.css`, `.scss` 파일을 생성해서 스타일링하는 방법입니다.
    
    각 방식의 기술적 차이점
    
    | **구분** | **CSS-in-JS** | **CSS-in-CSS** |
    | --- | --- | --- |
    | **정의** | JS 코드 내부에서 스타일을 정의 (예: styled-components, emotion) | 별도 스타일 파일에 정의 (.css, .scss 파일) |
    | **스타일 적용 방식** | 컴포넌트 렌더 시 동적으로 스타일 생성 및 삽입 (<style> 태그) | 정적 CSS 파일을 HTML에 <link>로 로드하거나 번들링 시 병합 |
    | **스코프 관리** | **자동 스코프 관리** 컴포넌트 단위로 클래스 이름 해시 처리 | 전역 스코프 기본, **수동 네이밍** 필요(*BEM 등 네이밍 룰 필요*) |
    | **동적 스타일링** | **props, state 등 JS 값 기반 동적 스타일링 가능** | JS와 별개라 상태 기반 스타일 적용 어려움 (class toggle 등 필요) |
    | **퍼포먼스** | **런타임에 스타일 계산→ 초기 렌더링 부담 발생** 가능 | **정적 스타일이므로 렌더링 성능 우수, FOUC 방지 용이** |
    | **서버 사이드 렌더링 (SSR)** | 별도 설정 필요 (ServerStyleSheet, extractCritical 등) | 정적 CSS는 기본적으로 SSR에 친화적 |
    | **도구 지원** | Babel 플러그인, Webpack 최적화, Devtool 지원 필요 | 대부분의 빌드툴에서 기본 지원, 설정 간편 |
    
    정리하면,
    
    **CSS-In-JS** (styled-components, emotion, tailwindcss)
    
    - **런타임**에 스타일을 계산하여, **초기 렌더링 시간이 증가**한다.
    - 별도의 CSS 파일을 생성하지 않아서 **유지보수가 편하다**.
    - **State, Props** 기반의 **동적 스타일링**이 가능하다.
    
    **CSS-In-CSS** (css-module, scss)
    
    - **정적 스타일이므로, 렌더링 성능이 우수하며 FOUC 방지에 용이**하다.
    - SSR 렌더링에 최적화 되어있다.
    - 모든 파일에 대한 생성과 네이밍에 심혈을 기울여야 한다.
    
    ### 선택 : CSS-In-Js
    
    ### 1. 런타임에 스타일을 계산하는 비용이 크지 않다.
    
    성능 실험 방법
    
    1. **Vite 번들러 기반 CSS-In-CSS / CSS-In-JS 동일 환경의 두가지 프로젝트 생성**
    2. **대표적인 각 스타일링 도구 추가**
        
        CSS-In-CSS : scss
        
        CSS-In-JS : Styled-Components
        
    3. **간단한 TODO 앱 구성**
        
        ![image](https://github.com/user-attachments/assets/bcc4a318-4910-4ee6-bfe2-fae2ac9a1052)
        
    4. 성능 분석
    
    <aside>
    
    1. **렌더링 성능**
        - DevTools Performance 탭에서 Component Mount Time 확인
        - Lighthouse 측정
    2. **번들 크기 비교**
        1. 빌드
        
        ```bash
        pnpm run build
        ```
        
        ~~b. 빌드 사이즈 비교 라이브러리 설치~~
        
        → 프로젝트 사이즈가 너무 작아서 확인 불가
        
        ```bash
        pnpm add --save-dev rollup-plugin-visualizer
        ```
        
        c. React Developer Tools (크롬 플로그인) → Profiler → Commit render time 측정
        
    </aside>
    
    ### 실험 결과
    
    1. **Lighthouse 결과**
        
        빌드 타임에 CSS 파일을 번들링하는 CSS-In-CSS (SCSS)는 비교적 초기 렌더링이 빠른 것을 확인가능
        
        |  | 비고 (설명) | CSS-In-CSS (SCSS) | CSS-In-CSS |
        | --- | --- | --- | --- |
        | First Contentiful Paint | 텍스트/이미지 등 **첫 콘텐츠 요소가 보이는 시점** | 1.2s | 1.4s |
        | Speed Index | 화면이 얼마나 빠르게 시각적으로 렌더링되는지를 숫자로 표현한 값 |  |  |
        
        CSS-In-CSS (SCSS)
        
        ![image](https://github.com/user-attachments/assets/c90a00d7-b399-4373-9063-a5a9d3e3cdd8)
        
        ![image](https://github.com/user-attachments/assets/0efea140-6f65-49db-a5b8-b7fbaea8af1c)
        
        CSS-In-JS (Styled-Components)
        
        ![image](https://github.com/user-attachments/assets/1f3b53a1-b96d-477d-8322-3f43227e19e4)
        
        ![image](https://github.com/user-attachments/assets/3892f184-3614-4f23-9af4-b826bfaac12a)
        
    2. **번들 크기 결과**
        
        
        CSS-In-CSS (SCSS)
        
        ![image](https://github.com/user-attachments/assets/4defc842-b9cb-4418-b783-fb925d6eeeed)
        
        CSS-In-JS (Styled-Components)
        
        ![image](https://github.com/user-attachments/assets/e760a52f-c8fb-4d5e-a5d6-b034b244be9c)
        
        결과 [표]
        
        | **항목** | **CSS-in-CSS** | **CSS-in-JS (styled-components)** |
        | --- | --- | --- |
        | **JS 번들 크기** | 188.30 kB (gzip: 59.40 kB) | **214.80 kB (gzip: 69.59 kB)** |
        | **CSS 파일 크기** | 1.34 kB (gzip: 0.65 kB) | **0.91 kB (gzip: 0.49 kB)** |
        | **총 gzip 크기 (JS + CSS)** | **60.05 kB** | **70.08 kB** |
        
        `styled-components`는 런타임에서 스타일을 구성하기 위해 자체 코드 (스타일 생성 로직, 해시 생성 등)를 포함해야 함 → JS 번들 크기가 **약 26kB (압축 기준 10kB) 증가**
        
    
    1. **React Devtools Profiler - Render Duration 결과**
        
        → 양 방식의 실험결과 동일
        
        CSS-In-CSS (SCSS)
        
        ![image](https://github.com/user-attachments/assets/86af8ce5-a2fe-4ee7-8562-59b67a9ace74)
        
        CSS-In-JS (Styled-Components)
        
        ![image](https://github.com/user-attachments/assets/4f48b021-0c5e-405d-a54d-f0b287974a11)
        
    
    ### 결론
    
    - Wifi 평균 속도(100Mbps)를 기반으로 10kb의 차이는 1ms도 차이가 나지 않는다. → 성능적 차이는 없다!
    - 렌더링 속도 0.2s (200ms) 도 의미가 없는 차이점은 아니다. 실제로 사람이 느낄 수 있는 **“인지 지연 임계점(>100ms)”**은 넘음 → 실제로 **눈에 띄는 정도는 아님**
        
        ✅ DX에 유리하고 편리한 스타일링 도구를 선택하자!
        
    
    ### **CSS-In-JS 채택**
    
    1. **가독성**
        1. CSS-In-CSS를 사용시 스타일링을 위해 여러 파일을 옮겨 다녀야 한다.
        2. 파일이 대략 ***2배** 되어, 프로젝트 구조의 유지보수에 방해된다.
    2. **동적 스타일 변경**
        1. Leafresh 서비스에서는 커뮤니티가 존재하는 만큼, 유저의 활동에 따른 스타일 변경이 많을 예정이다.
            
            → 동적 스타일 변경에 유리한 CSS-In-Js 선택
            
    3. **NPM 트렌드 및 팀원 스펙 고려**
        
        현실적인 부분으로, FE 팀원 모두가 CSS-In-JS에 익숙하며 한국 FE 시장도 CSS-In-CSS는 기피하고 있는 상황이다.
        
    
    ## CSS-In-JS 기술 선택
    
    ![image](https://github.com/user-attachments/assets/b824eb66-315e-4d7b-98a0-7390ac3f7379)
    
    1. **tailwindcss**
    2. **styled-components / emotion**
    3. **vanilla-extract**
    
    1. **vanilla-extract는 개발 생태계에서 충분한 정보가 부족하다.** 
        
        비교적 최근에 등장한 라이브러리로, 개발 커뮤니티가 적으므로 빠르게 개발해야 하는 현상황에서 에러 발생시 정보를 찾을 수 없을 것 같다고 생각하여 부적합하다고 판단하였다.
        
    2. **TailwindCSS  vs Styled-Components / Emotion**
        
        *(우선, Styled-Components와 Emotion은 문법이 비슷하여, 묶어서 표현하였다)*
        
        1. TailwindCSS는 스타일을 JSX 내부에 작성 ↔ Styled-Components와 Emotion은 JSX외부에 작성한다는 것이다.
        2. 또한, TailwindCSS는 정적 CSS를 제공하여서, 동적으로 사용하려면 추가 라이브러리(clsx 등)를 설치해야 한다. 
        
        | **항목** | **TailwindCSS** | **styled-components / Emotion** |
        | --- | --- | --- |
        | **스타일링 방식** | 유틸리티 클래스 기반 (class="bg-red-500") | JS 내에서 스타일 정의 (styled.div, `css``…```) |
        | **CSS 관리 위치** | HTML/JSX 내부에 클래스 형태로 삽입 | 컴포넌트와 함께 스타일 정의 |
        | **스타일 적용 시점** | 정적 CSS로 바로 적용 | 런타임에 JS 실행 후 스타일 생성 |
        | **디자인 시스템 구축** | 클래스 조합으로 가능 (추상화 어려움) | ThemeProvider 등으로 쉽게 구성 가능 |
        | **상태 기반 스타일링** | className 조건 조합 필요 | props 기반 조건부 스타일링 용이 |
        
        → Leafresh 프로젝트는 디자인 시스템까지 고려하고 있으며, 컴프넌트화 및 재사용성, 추상화를 중점으로 개발할 계획이다.
        
        이러한 관점에서 TailwindCSS 사용시 스타일과 JSX가 하나의 코드에서 작성되어 개발 복잡성을 향상시킬 것으로 예상된다
        
        따라서, Styled-Components / Emotion 중에서 사용하기로 하였다.
        
    
    1. **Styled-Components vs Emotion**
        
        두가지 스택의 차이점을 정리해보면 다음과 같다.
        
        | **항목** | **styled-components** | **Emotion** |
        | --- | --- | --- |
        | **SSR 호환성** | SSR 지원 (ServerStyleSheet) 필수 설정 필요 | **SSR 지원 우수**, extractCriticalToChunks로 간단 |
        | **App Router 호환성** | ✅ **공식 Next.js 예제 제공**, App Router 대응 확인됨 | ✅ **공식 대응 O**, 다만 EmotionCache 수동 설정 필요 |
        | **Streaming 렌더링 대응** | ❌ 기본 ServerStyleSheet는 streaming 미지원(이슈 있음) | ✅ **Emotion v10**부터 SSR 지원 |
        | **React 18 / HMR** | 잘 작동하나 복잡한 구성 시 버그 가능 | 더 **가볍고 안정적** |
        | **런타임 비용** | 상대적으로 큼 (스타일 해시 생성 포함) | 더 가볍고 빠름 |
        | **컴파일 타임 처리** | ❌ 없음 | ✅ @emotion/babel-plugin 사용 시 **컴파일 타임 스타일 추출** 가능 |
        | **디버깅/네이밍** | babel-plugin-styled-components 필요 | sourceMap, 자동 네이밍 기본 제공 |
        | **사용 편의성 (styled API)** | 직관적 (styled.div) | styled + css prop 선택 가능 (유연성) |
        1. 가장 큰 차이점은 Next.js 환경에서 **SSR에 대한 호환성 여부**로, Emotion에 비해 Styled-Component는 SSR에 비교적 취약하다.
            
            **Emotion은 v10부터 CSS-In-JS의 고질적인 문제인 SSR을 해결한 상태로 제공**하고 있다. [**(공식문서 링크)**](https://emotion.sh/docs/ssr)
            
            <aside>
            🗨️
            
            단, :nth-child() 선택자를 사용하는 경우에는 추가 작업이 필요합니다.
            
            자세한 사용은 공식문서([링크](https://emotion.sh/docs/ssr))를 참고
            
            → :nth-child()를 사용하지 않으면 된다. ~~(잘 사용하지 않기도 한다)~~
            
            </aside>
            
        2. Emotion은 gzip 파일 크기 6~8KB, styled-Components는 15~20KB로 **경량화**되어 있다.
            
            → Styled-Components는 해시 처리 비용으로 스타일 처리 속도가 느리다
            
    
    **결론 → Emotion 라이브러리 사용**
    
    ### 추가 `@emotion/babel-plugin` 사용
    
    - Emotion 스타일을 **최소화하고 최적화하기 위한 Babel 플러그인**
    - [**공식문서 링크**](https://emotion.sh/docs/@emotion/babel-plugin)
    
    - 예상되는 이슈 (간략)
        
        
        | **이슈** | **원인** | **해결책** |
        | --- | --- | --- |
        | SSR 시 스타일 누락 | 캐시 미설정 | @emotion/server + CacheProvider 구성 |
        | 타입 오류 (css prop 등) | jsxImportSource 누락 | tsconfig에 @emotion/react 설정 |
        | 클래스명 디버깅 불편 | Babel 플러그인 없음 | @emotion/babel-plugin 추가 |
        | React 18 streaming 미대응 | 오래된 SSR 방식 사용 | layout.tsx 기반 캐시 처리 권장 |
        | Theme 타입 오류 | 글로벌 타입 확장 누락 | emotion.d.ts로 타입 선언 |
- 데이터 페칭 및 캐싱
    
    **선택지 : Tanstack Query, SWR, RTK Query, Apollo Client**
    
    | **라이브러리** | **특징 요약** |
    | --- | --- |
    | **React Query (TanStack Query)** | 가장 널리 쓰이는 캐싱 중심 페칭 라이브러리 |
    | **SWR** | Next.js 팀이 만든 간결한 fetch 중심 캐싱 라이브러리 |
    | **RTK Query** | Redux 기반 상태관리와 결합된 강력한 데이터 페칭 도구 |
    | **Apollo Client** | GraphQL API 전용 캐싱 및 쿼리 클라이언트 |
    1. RTK Query
        
        Redux 기반이라 필요 없음으로 판단
        
    2. Apollo Client
        
        GraphQL 기반의 캐싱 및 쿼리 라이브러리라 필요 없음으로 판단
        
    3. **React Query vs SWR**
        
        **트랜드**
        
        ![image](https://github.com/user-attachments/assets/d56ea6b9-e064-4765-aff3-9d91824f5991)
        
        **차이점**
        
        1. **성능 및 최적화**
            - 렌더링 최적화
                - SWR은 쿼리마다 개별적으로 컴포넌트를 업데이트하기 때문에 쿼리 수가 많아지면 렌더링 성능이 떨어질 수 있다.
                - React Query는 **여러 컴포넌트가 동일한 쿼리를 사용할 경우, 한 번에 묶어서 업데이트하여 성능**이 더 좋다. → 리렌더링을 줄이고 성능 최적화 달성 가능
            - 캐싱 및 GC
                - SWR는 자동으로 데이터를 캐싱할 수 있지만, Stale Data(오래된 데이터)를 관리하는 방법이 부족하다. → 데이터가 자주 업데이트되지 않는 환경에서 적합
                - React Query는 **캐싱에 대한 세밀한 제어**가 가능함. (staleTime, cacheTime 등)
            - 라이브러리 크기
                - React Query는 SWR에 비해 가볍다.
                    
                    ![image](https://github.com/user-attachments/assets/6ab12292-74e9-47a9-8ccc-87d510689ff1)
                    
            
        2. **추가 기능**
            
            **React-Query** 제공 기능
            
            1. 페이지네이션, 무한스크롤 관련 기능을 제공하여 편리하다.
            2. 공식 DevTools 제공
                
                SWR에서 사용할 수 있는 [**크롬 확장자 DevTools**](https://github.com/koba04/swr-devtools/#how-to-use)가 존재하지만, 2년 넘게 업데이트가 없음.
                
            3. 오프라인 상태 (cache) 정의, 캐싱 제공
        
        1. **데이터 안정성 및 오류 처리**
            1. 데이터 안정성
                
                **SWR:** 최신 데이터를 즉시 반환하는 방식이므로 빠른 데이터 업데이트가 가능하지만, 이로 인해 race condition이 발생할 수 있다.
                
                **Tanstack-Query:** 데이터 요청 빈도와 캐싱을 제어할 수 있어 데이터 안정성이 더 높으며, race condition 발생 가능성을 줄인다.
                
                AbortSignal을 사용하면 반복되는 요청에 대한 Race Condition 발생을 막을 수 있습니다.
                
                Tanstack-Query에서는 AbortSignal을 사용하는 쿼리 함수에 대입해주면, 이를 토대로 자동으로 Abort 작업을 수행합니다.
                
                **AbortSignal이 발생하는 상황은 다음과 같습니다.**
                
                1. 동일한 queryKey로 새로운 쿼리 실행
                2. 컴포넌트 언마운트
                3. refetch() 호출
                4. enabled: false → 쿼리 비활성화
                
                단, **SWR에서는 AbortSignal에 따른 로직을 직접 구현**해야 합니다.
                
                ```tsx
                // src/utils/abortManager.ts
                const controllerMap = new Map<string, AbortController>()
                
                export function cancelIfExists(key: string) {
                  const existing = controllerMap.get(key)
                  if (existing) {
                    existing.abort()
                    controllerMap.delete(key)
                  }
                }
                
                export function createAbortController(key: string) {
                  cancelIfExists(key)
                  const controller = new AbortController()
                  controllerMap.set(key, controller)
                  return controller
                }
                ```
                
                ```tsx
                // fetcher.ts
                import { createAbortController } from './utils/abortManager'
                
                export const fetcherWithAbort = async (url: string) => {
                  const controller = createAbortController(url)
                  const res = await fetch(url, { signal: controller.signal })
                
                  if (!res.ok) throw new Error('Failed to fetch')
                
                  return res.json()
                }
                ```
                
            2. 에러 핸들링
                
                **SWR**: 오류 처리 시스템이 없어, 사용자가 직접 오류 처리를 구현해야 한다.
                
                **Tanstack-Query**: 내장된 에러 핸들링 시스템이 있어, 애플리케이션에서 발생하는 오류를 쉽게 관리할 수 있다. 복잡한 오류 처리가 필요한 애플리케이션에서 유리하다.
                
                Tanstack-Query의 에러 핸들링 시스템
                
                - 재시도 제어 및 설정 (retry, retryDealy 옵션)
                - DevTools 에서 onError 옵션 포함
                
                **Tanstack-Query의 쿼리 상태 머신**
                
                - loading → error → refetching → success 등의 흐름을 자동으로 추적
                    - error도 쿼리 캐시에 들어가서 이후 refetch에 활용 가능
                    - 이를 기반으로 DevTools에서 시각화/분석도 가능
                
                반면 SWR은 단순한 data, error, isLoading 세 값만 제공하는 **상태 없는 훅 구조**
                
            
    
    ### 결론
    
    다음과 같은 이유로 Tanstack-Query 선택하기로 하였다.
    
    ### v5.74.3을 선택한 이유
    
    <aside>
    📌
    
    1. Tanstack에는 다양한 프로젝트를 동시에 관리하고 있는데, v5.71.3이 마지막 React-Query 변경 버전입니다.
        
        이후 버전에서는 Test, Chore 등의 변경사항만 있으며 이는 개발하면서 고려하지 않아도 되는 사항입니다.
        
    2. 5.74.3에서 제공하는 **queryFilter Type 추론 제거 PR**로 인해 이전 버전 사용시 타입 추론 과정에서 똑같은 문제가 발생할 수 있기 때문에 타입 추론이 약해진 해당 버전으로 사용함.
        
        
        해당 버전의 대략적인 설명은, `queryKey[1]` 처럼 존재하지 않는 키에 접근할 때 타입스크립트에서 정적 타입 오류로 반환하고 있는 상황입니다.
        
        ```tsx
        import { QueryClient } from '@tanstack/react-query';
        
        const key = ['dogs']  as const;
        // No error
        new QueryClient().invalidateQueries({
          queryKey: key,
          exact: false,
          predicate: (query) => {
            // Make some kind of check on the rest of the query key creates an error
            if (query.queryKey[1] === 'owner') {
              return false;
            }
        
            return true;
          }
        });
        
        ```
        
        해당 오류는 queryFilters 에서 타입 추론을 TData, TError로 엄격하게 하고 있어서 발생하는 문제입니다.
        
        ```tsx
        const queryFilters: QueryFilters<
              TData,
              TError,
              TData,
              DataTag<QueryKey, TData, TError>
            > = {
              predicate(query) {
                expectTypeOf(query).toEqualTypeOf<
                  Query<TData, TError, TData, DataTag<QueryKey, TData, TError>>
                >()
                expectTypeOf(query.state.data).toEqualTypeOf<TData | undefined>()
                expectTypeOf(query.state.error).toEqualTypeOf<TError | null>()
                return false
              }
        ```
        
        이를 다음과 같이 **타입을 삭제하는 방향으로 롤백**했다고 진행했다고 합니다.
        
        ```tsx
        const queryFilters: QueryFilters<DataTag<QueryKey, TData, TError>> = {
              predicate(query) {
                expectTypeOf(query).toEqualTypeOf<
                  Query<unknown, Error, unknown, ReadonlyArray<unknown>>
                >()
                expectTypeOf(query.state.data).toEqualTypeOf<unknown>()
                expectTypeOf(query.state.error).toEqualTypeOf<Error | null>()
                return false
              }
        ```
        
    </aside>
    
    ### 외
    
    <aside>
    📌
    
    **Q: Next.js 에서는 fetch로 인해 Tanstack-Query를 사용하지 않아도 되는게 아닐까요?**
    
    fetch와 Tanstack-Query 모두 `caching`을 지원합니다.
    
    하지만 이 캐싱이 같은 캐싱은 아닙니다. 자세히 찾아보지 않은 상태에서 그저 캐싱이란 단어만 인지하면 **"아 둘 다 똑같은 기능 제공하나보다!"** 라고 생각하기 쉽지만 캐싱의 목적이 일부 상이합니다.
    
    **Tanstack-Query**는 클라이언트 사이드에서 일어나는 데이터 fetching 문제를 해결하기 위해서라면 
    
    **fetch** 함수는 데이터 공유가 어려운 서버컴포넌트의 특성에서 오는 데이터 fetching 문제를 해결하기 위함에 초점을 맞춥니다.
    
    |  | server component fetch | react-query |
    | --- | --- | --- |
    | **캐싱의 목적** | 데이터 공유가 어려운 **서버컴포넌트에서의 데이터 fetching 문제를 해결** | **클라이언트 사이드 데이터 fetching 과정**에서의 비용 절감 |
    | **데이터 상태 관리 방식** | **엔드포인트**와 옵션을 기준으로 관리 | **queryKey**를 기준으로 관리 |
    | **캐싱 스토어** | **서버 store** | **클라이언트 query store** |
    </aside>
    
- 트랜스파일링 및 모듈 번들러
    
    next.js 프레임워크를 사용하는 만큼, 기본 지원 및 지향하는 기술이 있다.
    
    트랜스파일링 : SWC
    
    모듈 번들러 : Webpack / turbopack
    
    트랜스파일링에서는 SWC를 그대로 사용한다.
    
    모듈 번들러는 **Production 환경에서 Webpack**, **Dev 환경에서 Production**을 사용하려고 한다.
    
    - next.js에서 공식적으로 아직 Turbopack을 Prod 환경에서 사용하기를 지원하지 않는다.
    
    <aside>
    📌
    
    **Webpack vs Turbopack**
    
    Webpack은 자바스크립트로 작성되었으며, Turbopack은 Rust 기반으로 작성되었다.
    
    Rust는 속도가 빠르다는 장점이 있어서, Turbopack은 기본적으로 속도가 빠르다.
    
    | **항목** | **Webpack** | **Turbopack** |
    | --- | --- | --- |
    | 초기 빌드 시간 | 18~30초 (대규모 프로젝트 기준) | 2~5초 |
    | HMR (변경 적용 시간) | 500~1000ms | **50~150ms** |
    | 빌드 캐시 재활용 | 느림 | 효율적 (Rust 캐시 활용) |
    
    Webpack은 모듈간의 의존관계가 생기는 디펜던시 그래프를 생성하는 방식을 사용한다.
    
    반면, Turbopack은 변경된 파일만 다시 분석, 그래프 전체 재탐색 하지 않는 방식을 사용한다.
    
    이는, **“같은 일을 2번하지 않고 캐시를 사용하는 것”**을 토대로 개발한 Turbopack의 핵심 아이디어라고 합니다.
    
    ![image](https://github.com/user-attachments/assets/9445cdbd-994b-4782-ba38-686425f62b69)
    
    → 캐싱을 이용하면 **Hot module replacement**를 하는 경우 매우 빠른 구동이 가능하다.
    
    하지만, 현재는 캐싱이 **인메모리캐시에 저장**된다고 합니다.
    
    즉, 프로세스가 살아있는 동안에만 저장되어서 아직은 개발용 서버에서만 사용되지만, 추후 캐시가 영구저장이 가능해지면 프로덕션에까지 확장시키고 미리 만들어져있는 캐시들을 공유할 수 있도록 한다고 합니다.
    
    </aside>
    
- 전역 상태 관리 라이브러리
    
    ## 고려사항
    
    - **Next.js 기반**: SSR 필수
    - **상태 분리**: 챌린지, 유저, 챗봇 등 독립 관리 필요
    - **TypeScript**: 정적 타입 관리 필수
    - **팀 협업**: 구조화 쉬운 패턴
    - **확장성**: 챌린지 시스템 및 커뮤니티 등 기능 확장 고려
    - **개발 속도**: MVP 개발 속도 중요(1차 mvp 개발 기간 2주)
    
    ---
    
    ## 후보 라이브러리
    
    - Zustand
    - Recoil
    - Jotai
    - Redux
    
    ---
    
    ### Zustand
    
    ![image](https://github.com/user-attachments/assets/0d3afa17-4215-4913-859c-e7b32ad59048)
    
    - flux 구조 기반
    - 단순성: 최소한의 API를 가지고 있으며 배우고 사용하기 쉬움
    - 보일러플레이트 없음: 다른 상태 관리 라이브러리와 달리, Zustand는 매우 적은 설정 코드만을 필요
    - Typescript 지원: Typescript와 잘 작동하며, 뛰어난 타입 추론을 제공
    - 미들웨어 지원: Zustand는 미들웨어를 통해 기능을 확장 가능
    - 개발자 도구 지원: Redux DevTools와 통합되어 Time-travel debugging 등 강력한 디버깅을 지원. 이에 더해 상태 변화를 실시간으로 모니터링할 수 있고, 상태 액션 히스토리를 확인 가능
    - 확장성: 주로 React와 함께 사용되지만, Zustand는 모든 Javascript 환경에서 사용될 수 있음
    
    ---
    
    ### Recoil
    
    ![image](https://github.com/user-attachments/assets/aeae4759-3e60-401e-af78-0dc67f33e7a4)
    
    - 아톰 구조로 동작
    - →아톰이 업데이트 됐을 경우, 해당 아톰을 구독한 컴포넌트들에 리렌더링 발생
    - `atom`, `selector` 구조로 선언적 상태 분리에 강점
    - **Recoil DevTools** 등 시각화 툴 지원
    - 비동기 상태 관리를 **selector family**, `useRecoilCallback` 등으로 처리 가능
    - **단점**: 전역 상태를 아톰으로 관리하지만 여러 컴포넌트에서 업데이트를 실행하면 사이드 이펙트 발생 할 수 있음
    
    ---
    
    ### Jotai
    
    - 매우 간단하고 **hook 기반의 미니멀한 상태 관리** 라이브러리
    - 아토믹 접근을 가짐 → 리코일과 비슷함
    - `primitive atom`, `derived atom`, `atomWithStorage`, `atomWithQuery` 등 확장 가능
    - **React 친화적인 상태 관리** 방식
    - 최근엔 **Provider 범위 설정** 및 **스코프 분리** 등도 지원
    - **단점**: 대규모 상태 설계 시 추상화가 부족해 **직관적 구조화 어려움**
    
    ---
    
    ### Redux
    
    ![image](https://github.com/user-attachments/assets/dd2747c6-d7cf-4300-ba9a-075e076299bf)
    
    - **상태 추적 및 로깅, DevTools, 미들웨어 확장성 최고 수준**
    - 복잡한 비동기 로직에 **Redux Thunk, Saga** 등 체계적 대응 가능
    - 글로벌 상태 하나로 관리하므로 설계 일관성은 뛰어남
    - Zustand처럼 Flux 구조에 기반하지만 엄격하게 준수함
    - **단점**:
        - 보일러플레이트 코드가 많아 개발 속도 저하
        - 설정/구조가 복잡해 초기 MVP 프로젝트에는 과도함
    
    ---
    
    ## 기술 비교
    
    ---
    
    Zustand vs Jotai
    
    Jotai는 상태를 더 작고 독립적인 Atom으로 분리하는 반면, Zustand는 단일 중앙집중식 스토어로 운영
    
    - jotaii와 zustand의 리렌더링 예상 횟수 그래프
    
    ![image](https://github.com/user-attachments/assets/c8852a2e-7123-477a-8db2-0cf8d482dbca) 
   
    | 기능 | 성능 우위 |
    | --- | --- |
    | **챌린지 인증 피드백** | Zustand |
    | 알림 상태 | Zustand |
    | **커뮤니티 글 상태** | Zustand |
    | **챗봇 대화 상태** | Zustand |
    - **Jotai**는 atom 기반으로 잘게 쪼갠 상태에 유리하지만, 많은 상태들이 연결되면 추적 비용 증가 → 렌더링 증가 가능성이 있음.
    - Zustand는 구독을 통해서 전역 상태를 사용할 수 있고, 중앙집중화 전역 접근이 가능하여 Leafresh와 같은 빈번한 상태 업데이트가 있을 경우 안정적인 성능을 보임
    
    ---
    
    Zustand vs recoil
    
    - recoil과 zustand의 리렌더링 예상 횟수 그래프
    
    ![image](https://github.com/user-attachments/assets/67ef6786-f995-46d0-9515-70bb42bc035b)
    
    | 기능 영역 | 성능 우위 |
    | --- | --- |
    | **챌린지 인증 피드백** | Zustand |
    | **나뭇잎 애니메이션** | 유사 |
    | **커뮤니티 글 상태** | Zustand |
    | **챗봇 대화 상태** | Zustand |
    - Recoil은 `atom/selector` 기반으로 미세 상태 제어가 가능하지만, 복잡한 구조에서는 렌더링 트리 추적 비용이 늘어날 수 있음
    - Zustand는 **subscribe 기반 선택적 렌더링**이 가능하여, 복잡하거나 빈번히 변하는 상태에 더 성능적으로 유리
    
    ---
    
    ### Zustand vs Redux
    
    zustand와 redux 모두 flux 패턴에 기반하는 상태 관리 라이브러리
    
    ![image](https://github.com/user-attachments/assets/c58cf4be-c1af-463a-a53d-d306d91bdd63)
    
    - **Redux**는 액션(Action), 리듀서(Reducer), 스토어(Store)의 세 가지 주요 요소로 상태를 관리. 이러한 구조는 상태 변화의 흐름을 명확하게 하지만, 초기 설정과 코드 작성이 복잡함
    - **Zustand**는 상태와 상태 변경 함수를 함께 정의하는 방식으로 작동해. 이를 통해 코드의 양을 줄이고, 상태 관리가 직관적으로 가능
    - Zustand와 Redux 모두 불변 상태 모델을 따르지만, Redux는 광점위한 보일러플레이트 코드를 수반
    - 두 라이브러리 모두 전역 상태를 관리하고 업데이트할 수 있게 해주며, 훅을 통해 상태에 접근가능
    - Zustand는 Redux보다는 직관적인 라이브러리로, 상태를 읽고 업데이트 하기 위한 훅과 상태 업데이트를 수행하기 위한 액션을 포함하여 최소한의 코드로 상태 관리 및 업데이트가 가능
    - redux와 zustand의 리렌더링 예상 횟수 그래프
    
    | 기능 영역 | 성능 우위 |
    | --- | --- |
    | 챌린지 인증 피드백 | Zustand |
    | 알린 상태 | Zustand |
    | 커뮤니티 글 상태 | Zustand |
    | 챗봇 대화 상태 | Zustand |
    
    | 항목 | Redux | Zustand |
    | --- | --- | --- |
    | 상태 정의 방식 | `slice`, `action`, `reducer` 분리 | 함수형 `store` 정의 |
    | 타입스크립트 적용 | 강력 (Toolkit 기반) | 추론 우수, 설정 간편 |
    | 초기 세팅 복잡도 | Provider, store 구성 필요 | `create` 하나로 시작 |
    | 러닝커브 | 높음 (패턴 학습 필요) | 낮음, 직관적 |
    | 미들웨어 확장 | Redux middleware, Saga/Thunk 등 풍부 | `persist`, `devtools`, `immer` 등 확장 가능 |
    | 협업 안정성 | slice 기반으로 명확 | 컨벤션 없으면 혼란 가능 |
    | 상태 관리 | 강함 | 가벼움 |
    
    ---
    
    결론: Zustand
    
    ### 선택 이유
    
    - **store 단위로 역할 분리 가능**
        
        → 예: `useUserStore`, `useChallengeStore`, `useChatbotStore` 등
        
    - **Next.js + TypeScript**에 최적화
        
        → SSR 호환 및 타입 추론 우수
        
    - **가벼우면서 확장성 있음**
        
        → persist, middleware, DevTools 등 유연하게 적용 가능
        
        → 2차 배포와 확장성을 고려
        
    - Tanstack Query와 사용 시, 클라이언트와 서버 상태를 명확히 나눠서 사용 가능
    
    ```jsx
    // react-query
    const { data: userData } = useQuery(['user', id], fetchUser);
    
    // zustand 저장
    useEffect(() => {
      if (userData) {
        useUserStore.getState().setUser(userData);
      }
    }, [userData]);
    ```
    
    - **불필요한 리렌더링 최소화**
        
        → selector 패턴 없이도 고성능 구현 가능, 렌더링 없이 값 공유
        
    - **간결한 API로 학습 난이도 낮고 협업에 유리**
    
    ---
    
    ## 최종 결론
    
    > Leafresh는 다양한 역할 기반의 전역 상태 관리가 필요한 중형 규모 프로젝트로,
    > 
    > 
    > **Zustand는 성능, 간결함, 구조화, 확장성, SSR 호환성 측면에서 가장 적합한 선택지로 판단**
    > 
    
    ### Zustand 버전 - 5.0.3
    
    - 기존의 `default export` 가 제거되어 명시적으로 바뀜 → 모듈 일관성 부여, 번들 최적화
    - → `TypeError: create is not a function` 문제 예방
    - TypeScript 최신 버전과 호환성 강화
    - ES5 및 UMD/SystemJS에 대한 지원이 제거되어, 현대적인 모듈 시스템에 최적화
- UI 라이브러리
    
    ### 1. 컴포넌트 라이브러리
    
    **선택지: Radix UI, Shadcn, MUI, Chakra-UI**
    
    1. Emotion 기반의 UI 라이브러리를 선택 → shadcn, radix ui 탈락
    2. MUI vs Chakra-UI
        
        서비스를 제작하면서 중요하게 생각하는 점은, shadcn 처럼 자유롭게 스타일을 수정 및 변경할 수 있는지 여부였다.
        
        몇몇 컴포넌트 (모달, 토스트) 등은 직접 제작할 수 있지만, 달력과 같은 복잡한 컴포넌트는 직접 사용하기보다 제공되는 컴포넌트를 사용하는게 편리하다.
        
        “쉬운 커스터마이징”의 관점에서 Chakra-UI + Emotion은 좋은 선택이다.
        
        다음과 같이 커스터마이징이 가능하다.
        
        ```tsx
        // theme/components/Button.ts
        export const Button = {
          baseStyle: {
            fontWeight: 'bold',
            borderRadius: 'md',
          },
          variants: {
            solid: {
              bg: 'green.400',
              color: 'white',
            },
          },
        }
        
        // theme/index.ts
        export const theme = extendTheme({
          components: { Button },
        })
        ```
        
        반면, MUI에서는 아래와 같이 커스터마이징을 하는데, 이는 구조가 깊고 클래스명도 난해하며 복잡한 커스터마이징에는 불편하거나 비효율적이다.
        
        ```tsx
        const theme = createTheme({
          components: {
            MuiButton: {
              styleOverrides: {
                root: {
                  borderRadius: 8,
                },
              },
            },
          },
        })
        ```
        
    
    ### 2.  아이콘 라이브러리
    
    **LucideIcon**
    
    어떤 라이브러리르 사용하던, Chakra-UI의 Icon 컴포넌트에 as 속성을 통해 아이콘을 할당할 수 있어, 편리하게 개발이 가능하다.
    
    사용 경험이 많고, 피그마 플러그인을 제공하며, 이쁜 디자인을 가진 Lucide Icon을 사용한다.
    
    ```tsx
    import { Icon } from '@chakra-ui/react'
    import { Heart } from 'lucide-react'
    
    <Icon as={Heart} boxSize={6} color="red.400" />
    ```
    
- 테스팅 라이브러리
    
    **선택지: Vitest or Jest + React Testing Library**
    
    무엇을 사용하던, Vitest와 Jest는 거의 동일한 사용법과 테스트는 데브환경에서 작동하기 때문에 성능에 영향을 끼치지 않는다고 생각한다.
    
    따라서, 테스트 환경에서의 시간적 절약을 최소화하기 위해 간단한 라이브러리를 사용하고자 한다.
    
    스타트업 시간이 몇배빠른 Vitest를 사용하기로 했다.
    
- 패키지 관리 도구
    
    **선택지: npm, pnpm, yarn, bun**
    
    1. 안정성과 생태계 호환성을 고려하여 실험적 상태의 **bun은 제외**하였다.
    2. yarn v1은 성능, 디스크 관리 측면에서 npm과 큰 차이가 없어 사실상 npm과 유사하며, yarn v2 이상은 Plug’n’Play와 같은 독자적인 구조로 인해 설정 복잡도가 높고 호환성 이슈가 있을 수 있다.
    
    ---
    
    ### **npm vs pnpm**
    
    서비스를 제작하면서 중요하게 고려한 것은 다음과 같다
    
    - **빠른 설치 속도**
    - **디스크 효율성**
    - **의존성 충돌 방지**
    - **CI/CD 환경에서의 일관된 설치 결과**
    - **Next.js + Emotion + React Query 등 다양한 라이브러리와의 호환성**
    
    기본적으로 npm은 안정성이 높고 생태계 호환성이 좋지만,
    
    의존성 구조가 중첩(flat한 node_modules)되고, 중복 설치로 디스크 낭비가 발생하며, 속도 역시 다소 느리다.
    
    반면, pnpm은 다음과 같은 기술적 장점이 있다:
    
    ---
    
    ### **pnpm의 기술적 장점**
    
    1. **중복 없는 패키지 설치**: node_modules에 실제 파일을 복사하지 않고, 전역 저장소에 저장 후 하드 링크로 연결
        
        → 디스크 공간 절약 + 캐시 기반 설치 속도 대폭 향상
        
    2. **엄격한 의존성 관리**: 패키지가 명시하지 않은 모듈은 접근할 수 없는 구조로 인해,
        
        **의존성 누락/중복 문제를 조기에 발견 가능**
        
    3. **빠른 설치 속도**: npm install 대비 수배 빠른 설치 속도
        
        → react, chakra-ui, lucide, @tanstack/react-query 등 수십 개 패키지를 몇 초 내 설치 가능
        
    4. **보다 안정적인 lockfile**: pnpm-lock.yaml은 구조화된 YAML 포맷으로, 충돌이 적고 병합이 쉬워
        
        **협업 환경**에서 더 유리
        
    5. **Next.js, Emotion, TypeScript 등과 완벽한 호환성**: 설정을 변경하지 않고도 대부분의 도구와 함께 안정적으로 동작
    
- 유틸리티 라이브러리
    
    ### 1. 자바스크립트 유틸
    
    **선택지 : Lodash, Underscore, Ramda, Rambda, Just, es-toolkit**
    
    ![image](https://github.com/user-attachments/assets/38e42acb-6db1-4944-a6c6-0d50161962c6)
    
    ![image](https://github.com/user-attachments/assets/fa2f8356-a9d6-4141-afed-80fccb348a74)
    
    1. **ramda**는 업데이트 주기가 너무 길다 (1 ~ 6개월) → 급하게 오류를 해결해야 하는 경우 번거롭다.
    
    유틸리티 함수 라이브러리르 선정할때 Leadfresh FE팀은 다음 사항들을 우선순위로 선정하였습니다.
    
    1. 트리 쉐이킹 여부
    2. 엄격한 타입 체킹을 위한 Typescript 지원 여부
    3. CJS / ES6 지원 가능성
    4. 작은 번들 크기 
    
    이를 표로 비교하면
    
    | **항목** | **es-toolkit** | **lodash** | **rambda** | **underscore** |
    | --- | --- | --- | --- | --- |
    | **1. 트리 쉐이킹 지원** | ✅ 완벽 지원(모듈 단위 export) | ❌ 기본 lodash는 불가✅ lodash-es 사용 시 가능 | ⚠️ 부분 지원(명시적 import 시만 가능) | ❌ 전혀 지원 안 됨 |
    | **2. TypeScript 지원** | ✅ 완전 지원(TS로 작성됨) | ⚠️ 제한적 지원(JS 기반 + DefinitelyTyped 타입) | ⚠️ 제한적 지원(JS 기반 + 일부 타입만 정확) | ❌ 공식 TS 지원 없음 |
    | **3. CJS / ESM 지원** | ✅ ESM 기반(Vite, Next 완벽 호환) | ✅ CJS (기본)✅ lodash-es로 ESM 지원 | ✅ CJS + ESM (v7 이상) | ❌ CJS만 지원 |
    | **4. 번들 크기 (gzip 기준)** | ✅ 매우 작음 (~3KB) | ❌ 큼 (~70KB 전체)→ lodash-es도 ~65KB | 중간 (~13–20KB) | 중간 (~16KB) |
    
    모든 항목에 해당하거나 최적의 조건을 만족하는 라이브러리는 **es-toolkit** 이므로, 이를 선택하기로 하였습니다.
    
    <aside>
    💡
    
    **es-toolkit**은 토스(비바리퍼블리카)에서 제작한 유틸리티 라이브러리입니다.
    
    </aside>
    
    ### 2. 날짜 / 시간 처리
    
    **선택지 : date-fns, Moment.js, dayjs**
    
    ![image](https://github.com/user-attachments/assets/4bf5ddf2-9e3f-49d1-93e9-ac2732bdc232)
    
    ![image](https://github.com/user-attachments/assets/c705804f-b0ea-411b-a7cd-ab5956197235)
    
    날짜 및 시간 처리 유틸리티 함수도 [**1. 기타 유틸 함수**](https://www.notion.so/1d1d85adc2df80c98f22e9206fc511dc?pvs=21)와 동일한 기준으로 선정하였다.
    
    | **항목** | **date-fns** | **moment.js** | **dayjs** |
    | --- | --- | --- | --- |
    | **모듈 방식** | ✅ 함수별 개별 import (트리쉐이킹 OK) | ❌ 전역 객체 방식 (무거움) | ✅ 모듈형 구조 (moment 스타일 유지) |
    | **ESM 지원** | ✅ | ❌ 기본 CJS | ✅ |
    | **크기** | ✅ 21MB | ❌ 4.15MB | ✅ 655KB |
    | **타입스크립트 지원** | ✅ 완전 지원 | ❌ 제한적 | ✅ 완전 지원 |
    | **포맷 유연성** | ✅ 매우 유연 | ✅ 우수 | ✅ 비슷하게 좋음 |
    | **불변성** | ✅ 순수 함수 (변경 X) | ❌ 원본 변경 | ✅ 불변성 있음 |
    | **로케일/타임존 지원** | ✅ 로케일, 일부 타임존 지원 | ✅ 강력 | ✅ Moment 수준으로 제공 (플러그인 기반) |
    | **사용성** | 함수형 (format(date, 'yyyy-MM-dd')) | 체이닝 (moment().format()) | 체이닝 (dayjs().format()) |
    
    date-fns와 dayjs는 moment.js에 비교하였을때 준수한 성능을 보이므로, 둘 중에 선택하기로 결정.
    
    FE 개발 측면에서 date-fns는 함수 기반 / dayjs는 체이닝 방식으로 구현되어 있다는 점이 가장 큰 차이점입니다.
    
    ```tsx
    // date-fns 함수 방식
    import { format } from 'date-fns'
    
    const result = format(new Date(2025, 3, 15), 'yyyy-MM-dd') // '2025-04-15'
    ```
    
    ```tsx
    // dayjs 체이닝 방식
    import dayjs from 'dayjs'
    
    const result = dayjs(new Date(2025, 3, 15)).format('YYYY-MM-DD') // '2025-04-15'
    ```
    
    ### 3. 폼 유효성 검사
    
    **선택지 : React Hook Form  / Formik**
    
    ![image](https://github.com/user-attachments/assets/9a2a4485-21af-46b1-8f42-723114fdaa7c)
    
    ![image](https://github.com/user-attachments/assets/00730754-800a-4fbb-9e6d-d8ccedae38a5)
    
    두가지 선택지 중에서 가장 큰 차이점은
    
    1. React-Hook-Form은 UnControlled 상태 관리 / formik은 Controlled 상태로 폼을 관리합니다.
        
        <aside>
        💡
        
        **Controlled vs Uncontrolled 방식**
        
        Controlled 방식은 state 처럼 상태를 지속해서 업데이트하는 방식으로 트래킹하는 방법입니다.
        
        UnControlled 방식은 ref 처럼 돔에서 직접 값을 읽는 방식으로 트래킹하는 방법입니다.
        
        </aside>
        
    2. 의존성
        
        두 라이브러리는 의존하고 있는 라이브러리에서 차이가 있습니다.
        
        formik
        
        ![image](https://github.com/user-attachments/assets/c0cf9d73-5a31-4bcf-9aff-3a23e36e0c36)
        
        react-hook-form
        
        ![image](https://github.com/user-attachments/assets/1dab682b-cf53-4bee-8a98-e1ccb256a2ce)
        
        React-Hook-Form은 100% 자체제작 되었으며, formik은 lodash를 참조합니다.
        
        문제는 Lodash를 사용하지 않고, es-toolkit을 사용하기로 하였는데 formik을 사용하는 것은 모순이라고 생각했습니다.
        
        또한, es-toolkit을 저버리고, lodash + formik 조합보다 es-toolkit의 트리쉐이킹 장점이 더 좋다고 생각하여, formik이 매력적이라고 느껴지지 않았습니다.
        
    
    ### **4. 스키마 기반 유효성 + 타입 안정성**
    
    **선택지 : zod, yup**
    
    ![image](https://github.com/user-attachments/assets/67210d43-d71f-44ef-addd-a9ea537a1c5a)
    
    ![image](https://github.com/user-attachments/assets/4bd564ae-5493-439e-9f9e-e87f6ad8f72c)
    
    zop 과 yup도 함수 선언형 / 체인형의 특징을 지니고 있었다.
    
    체인형 보다는 선언형을 선호하는 저희 팀에서는 zop을 사용하기로 하였습니다.
    
- Node.js 버전
    
    > **기획된 스택이 지원하는 버전을 토대로 가장 마지막에 정해진 항목입니다.**
    > 
    
    대부분의 라이브러리는 최소 node.js 버전을 명시하므로, 최신 버전을 사용해도 무리가 없다고 판단했습니다
    
     node.js의 경우 최신 LTS 버전을 사용하기로 하였습니다 → **v22.14.0**
    
- 개발환경
    
    eslint, prettier, husky를 사용하기로 했습니다. (개발환경은 특별한 이유가 없습니다.)
    
    <aside>
    💡
    
    husky란?
    
    Commit, Push 전에 pre-commit 단계를 거쳐, Linting을 수행하는 라이브러리
    
    </aside>
    

## 추가

- nextjs + tanstack-query 환경에서의 **fetch vs axios**
    
    axios의 장점은 다음과 같습니다.
    
    | **장점** | **설명** |
    | --- | --- |
    | **자동 JSON 변환** | 응답 데이터를 자동으로 JSON.parse() 처리 (fetch는 수동 .json() 필요) |
    | **요청/응답 인터셉터** | 요청 전에 토큰 추가, 응답 후 에러 처리 등을 전역에서 관리 가능 |
    | **타임아웃 설정** | 요청 제한 시간 쉽게 설정 가능 (timeout: 5000) |
    | **요청 취소 지원** | AbortController 없이도 취소 토큰으로 요청 중단 가능 |
    | **CSRF 보호 기능 내장** | 쿠키 기반 요청 시 CSRF 토큰 자동 설정 가능 (withCredentials: true) |
    
    현재 개발환경 (Next.js, tanstack-query)에서는 다음 장점들을 직접 구현할 수 있고, 기능을 포함하고 있습니다.
    
    먼저 커스텀 Fetch 구현을 통해 쉽게 설정할 수 있는 것은 **자동 JSON 변환, 타임아웃 설정, 요청 취소 지원, CSRF 보호**입니다.
    
    예시) Custom Fetch
    
    유틸 및 타입
    
    ```tsx
    // utils/fetcher.ts
    function getCsrfTokenFromCookie(name = 'XSRF-TOKEN'): string | null {
      if (typeof document === 'undefined') return null
    
      const cookies = document.cookie.split(';')
      for (let cookie of cookies) {
        const [key, value] = cookie.trim().split('=')
        if (key === name) return decodeURIComponent(value)
      }
      return null
    }
    
    type FetcherConfig = {
      timeout?: number
      signal?: AbortSignal
    }
    ```
    
    커스텀 페칭 함수
    
    ```tsx
    export const fetcher = async <T = any>(
      url: string,
      options: RequestInit = {},
      config: FetcherConfig = {}
    ): Promise<T> => {
      const controller = new AbortController()
      const timeout = config.timeout ?? 8000
    
      const timeoutId = setTimeout(() => {
        controller.abort()
      }, timeout)
    
      // 🔒 CSRF 토큰 꺼내기
      const csrfToken = getCsrfTokenFromCookie()
    
      try {
        const response = await fetch(url, {
          ...options,
          signal: config.signal ?? controller.signal,
          credentials: 'include', // 🔑 쿠키 전송 필수
          headers: {
            'Content-Type': 'application/json',
            'X-CSRF-Token': csrfToken ?? '',
            ...(options.headers || {}),
          },
        })
    
        clearTimeout(timeoutId)
    
        if (!response.ok) {
          const errorBody = await response.text().catch(() => '')
          throw new Error(`HTTP ${response.status} - ${response.statusText}\n${errorBody}`)
        }
    
        const contentType = response.headers.get('content-type')
        if (contentType?.includes('application/json')) {
          return response.json() as Promise<T>
        }
    
        return response.text() as unknown as Promise<T>
      } catch (err) {
        clearTimeout(timeoutId)
        if ((err as any).name === 'AbortError') {
          throw new Error('요청이 타임아웃되었거나 취소되었습니다.')
        }
        throw err
      }
    }
    ```
    
    **추가**
    
    1. **요청/응답 인터셉터**
        
        **nextjs 미들웨어**로 구현하면 됩니다.
        
    2. **요청 취소**
        
        커스텀 Fetch 외, Tanstack Query가 제공하는 `cancelQuires` 를 통해 구현 가능하기도 합니다.
        
        ```tsx
        const query = useQuery({
          queryKey: ['todos'],
          queryFn: async ({ signal }) => {
            const resp = await fetch('/todos', { signal })
            return resp.json()
          },
        })
        
        const queryClient = useQueryClient()
        
        return (
          <button
            onClick={(e) => {
              e.preventDefault()
              queryClient.cancelQueries({ queryKey: ['todos'] })
            }}
          >
            Cancel
          </button>
        )
        ```
        
    
    > 위의 근거로, axios 라이브러리의 기능들은 현재 개발환경에서 직접 구현할 수 있는 사항들로 판단되어 사용하지 않고자 합니다.
    > 
    

## 최종 기술 및 버전

| 종류 | 분류 | 상세 기술명 | 버전 |
| --- | --- | --- | --- |
| 언어 |  | **Typescript** | 5.4.5 |
| 메인 라이브러리 / 프레임워크 |  | **next.js** | 15.3/0 |
| 스타일링 도구 |  | **Emotion** | 11.14.0 |
| 데이터 페칭 및 캐싱 |  | **Tanstack Query** | 5.74.3 |
| 모듈 번들러 |  | **Webpack (prod)<br>Turbopack (dev)** | 5<br>2 |
| 전역 상태 관리 |  | **zustand** | 5.0.3 |
| UI 라이브러리 | 컴포넌트 라이브러리 | **Chakra-UI** | 3.16.0 |
|  | 아이콘 라이브러리 | **LucideIcon** | 0.488.0 |
|  | 테스팅 라이브러리 | **Vitest<br>React Testing Library** | 3.1.1<br>16.3.0 |
| 패키지 관리 도구 |  | **pnpm** | 10.8.1 |
| 자바스크립트 유틸 라이브러리 |  | **es-toolkit** | 1.35.0 |
| 날짜 / 시간처리 |  | **date-fns** | 4.1.0 |
| 폼 유효성 검사 |  | **React-Hook-Form** | 7.55.0 |
| 스키마 기반 유효성 검사 |  | **zod** | 3.24.3 |
| 개발환경 | 정적 분석 도구 | **eslint** | 9.24.0 |
|  | 코드 포메터 | **prettier** | 3.5.3 |
|  | Git Hook 관리 도구 | **husky** | 9.1.7 |

