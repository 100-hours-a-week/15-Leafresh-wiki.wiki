- 유틸리티 라이브러리
    
    ### 1. 자바스크립트 유틸
    
    **선택지 : Lodash, Underscore, Ramda, Rambda, Just, es-toolkit**
    
    ![image.png](attachment:8d2b88d1-c2fe-4d3e-9522-1e825a12d2f6:image.png)
    
    ![image.png](attachment:3dfdc15b-3f41-45bd-b8e3-5e4e5881b1ae:image.png)
    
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
    
    ![image.png](attachment:e24c1a8d-06e8-497f-ac75-97a423561af0:image.png)
    
    ![image.png](attachment:d0170150-5161-4962-aa7d-fe754a5833c9:image.png)
    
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
    
    ![image.png](attachment:14bc21cf-2d05-4fe4-899b-537dc4da9e5c:image.png)
    
    ![image.png](attachment:7f308a43-225a-4255-8677-dfd9b8efa81a:image.png)
    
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
        
        ![image.png](attachment:0543af53-fcfe-44a8-ad90-ac7757161737:image.png)
        
        react-hook-form
        
        ![image.png](attachment:ecbdc229-91bc-43cc-8071-369bf5010e90:image.png)
        
        React-Hook-Form은 100% 자체제작 되었으며, formik은 lodash를 참조합니다.
        
        문제는 Lodash를 사용하지 않고, es-toolkit을 사용하기로 하였는데 formik을 사용하는 것은 모순이라고 생각했습니다.
        
        또한, es-toolkit을 저버리고, lodash + formik 조합보다 es-toolkit의 트리쉐이킹 장점이 더 좋다고 생각하여, formik이 매력적이라고 느껴지지 않았습니다.
        
    
    ### **4. 스키마 기반 유효성 + 타입 안정성**
    
    **선택지 : zod, yup**
    
    ![image.png](attachment:1139e507-4aec-4ba0-b164-728b7092b15d:image.png)
    
    ![image.png](attachment:5b1005f8-63c8-475c-a444-3519e77e8d69:image.png)
    
    zop 과 yup도 함수 선언형 / 체인형의 특징을 지니고 있었다.
    
    체인형 보다는 선언형을 선호하는 저희 팀에서는 zop을 사용하기로 하였습니다.