## 1. 폴더 구조

### 1.1 FSD (Featured-Sliced Design) 구조

FSD 구조는 Layers - Slices - Segments 단위로 프로젝트를 구성합니다.

또한, 다음과 같은 규칙으로 구성되어야 합니다.

**1. 각 레이어는 자신보다 상위에 있는 레이어만 의존할 수 있다. (app은 모든 레이어에 의존가능하지만 shared는 다른 레이어에 의존할 수 없습니다.)**

**2. index.ts 파일을 통해 하위 레이어가 진입할 수 있는 코드를 명시한다**

이 규칙들을 기본으로하며 각 레이어에서는 크게 4개의 하위 폴더구조를 지닐 수 있습니다.

<img width="600" alt="image" src="https://github.com/user-attachments/assets/10d965d3-a532-4763-9cc2-897cb9565064" />

### 1.1.1 Layers

FSD에는 기본적으로 총 7가지 레이어가 존재합니다.

- **(하위 레이어)** **shared - entities - features - widgets - app** **(상위 레이어)**
    - `processes` 의 경우 공식문서에서 Deprecated 되어서 생략합니다.
    - `pages`의 경우 Next.js를 사용함에 따라 폴더 구조로 라우팅이 가능하므로 생략합니다.
- 각 레이어의 역할은 다음과 같습니다.
    - `app` : nextjs의 페이지가 정의되는 폴더입니다.
    - `widgets` : 독립적이고 **큰 기능 또는 UI 덩어리**를 의미하며, **하나의 유스케이스** 전체를 전달하는 컴포넌트입니다.
        
        > 페이지에서 하나의 Section을 담당
        > 
    - `features` : 비즈니스 가치를 제공하는 **하나의 기능 단위**로, **재사용 가능한 형태로 구현된 사용자 액션 → 사용자 상호작용**
    - `entities` : 프로젝트에서 다루는 **핵심 비즈니스 엔티티**들을 의미
    - `shared` : 특정한 비즈니스 로직에 종속되지 않고 **재사용 가능한 컴포넌트와 유틸리티**가 포함됩니다. UI 도 있을 수 있고 유틸 함수들이 포함될 수 있습니다.

```bash
public/
├── font/             # 폰트 파일
├── icon/             # 정적 아이콘 파일
├── images/           # 정적 이미지 파일
│
src/
├── app/              # Next.js 앱 라우터 
│
├── widgets/          # 레이아웃 컴포넌트 
│
├── features/         # 기능 단위 폴더 (페이지/사용자 플로우 중심)
│
├── entities/         # 비즈니스 핵심 엔티티 단위
│
├── shared/           # 프로젝트 전체 공통 모듈
│
├── middleware.ts     # Next.js 미들웨어
├── package.json
├── tsconfig.json
└── ...
```

### 1.1.2 Slices

Slices는 각 레이어의 하위 디렉토리로 코드를 그룹화하는 것에 목적이 있습니다.

이는 서비스의 도메인을 단위로 폴더를 구성합니다.

**서비스 도메인 목록**

1. **main :** 메인화면
2. **challenge :** 챌린지와 관련된 탭, 페이지 전체를 의미합니다.
3. **feed :** 피드 탭
4. **store :** 나뭇잎 상점 관련 탭을 의미합니다.
5. **member :** 마이페이지 및 회원 관련 페이지 및 기능 전체를 의미합니다.

```bash
# 예시: Layer(entities) + slices
entities/          # Layer
├── challenge/     # Slice
├── feed/          # Slice   
├── store/         # Slice
├── member/        # Slice
```

### 1.1.3 Segments

각 레이어의 슬라이스는 세그먼트를 가지는데, 필요한 폴더만 채택하여 사용합니다.

사용가능한 세그먼트 목록

- `api` - 필요한 서버 요청.
- `ui` - 슬라이스의 UI 컴포넌트.
- `model` - 비즈니스 로직, 즉 상태와의 상호 작용. actions 및 selectors가 이에 해당
- `lib` - 슬라이스 내에서 사용되는 보조 기능.
- `config` - 슬라이스에 필요한 구성값이지만 구성 세그먼트는 거의 필요하지 않음.
- `consts` - 상수 데이터

각 Layer의 각 Slice가 가지는 Segments는 다음과 같습니다.

1. **widgets (전체 컴포넌트)** 
    
    (각 widget에 대해)
    
    - `model` : 각 전체 컴포넌트를 구성하는 타입, 상수 (Type + Props)
        - `types` : 타입 정의 파일
        - `consts` : **정적 데이터 → entities로 옮기기!**
    - `ui` : 각 페이지를 구성하는 컴포넌트의 본체 + CSS
        - `styles` : 스타일 파일
        - `**` : 위젯 파일
2. **features (기능)**
    
    (각 Slice의 Segment - 폴더에 대해)
    
    - `api` : 해당 폴더의 api를 활용한 Tanstack-Query의 `Query`, `Mutation`을 반환하는 **API 커스텀 훅 함수**
    - `components`  : widget을 구성하는 컴포넌트 + CSS
        
        (각 컴포넌트에 대해)
        
        - `model`
            - `types` : 타입 정의 파일
            - `(consts)` : 해당 컴포넌트에서만 사용하는 상수 파일
        - `ui`
            - `컴포넌트 파일`
            - `styles` : 스타일 파일
    - `model` : widget을 구성하는 상수, 타입
    - `lib` : 유틸 함수
    
3. **entities (데이터)**
    
    (각 Slice에 대해)
    
    - `api` : `get-` `update-` `delete-` 등의 동사로 시작하는 **API 호출 함수**
    - `model`
        - `types` : 타입 정의 파일
        - `consts`: 해당 Slice의 정적 데이터 (상수)
    
    > **데이터만을 다루는 Segment로 별도의 ui 폴더는 불필요합니다.**
    > 

1. **shared (공통)**
    - `components`
    - `config`
        - `provider`
    - `hooks`
    - `context`
    - `consts`
    - `lib`
        - `ui`
        - `api`
        - `types`
        - `styles`
        - `utils`
            - `date`
    

### 1.1.4 공개 · 비공개 API

1. 모든 파일에 `index.ts` 를 통해 외부로 공개하고 싶은 파일을 지정합니다.
2. 타입스크립트 설정 (tsconfig.json)을 통해 다음과 같이 폴더 경로를 세분화합니다.
    
    ```json
    "paths": {
      "@public/*": ["./public/*"],
      "@app/*": ["./src/app/*"],
      "@widgets/*": ["./src/widgets/*"],
      "@features/*": ["./src/features/*"],
      "@entities/*": ["./src/entities/*"],
      "@shared/*": ["./src/shared/*"]
    }
    ```
    
    - 같은 폴더에 위치하는 경우 상대경로 (”../”) 등을 통해 import합니다.
        
        예시
        
        ```tsx
        import { ChallengeGroupVerificationListPageProps } from '../model/types'
        ```
        
    - 외부 폴더에 위치하는 경우 모두 하나의 import를 통해 관리합니다.
        
        예시
        
        ```tsx
        import { ChallengeGroupDetailsPage } from '@widgets/challenge'
        ```
        

### 1.1.5 스타일링 코드 관리

1. 스타일링 코드는 외부 `*.style.ts` 파일에 관리하며, 모든 스타일을 `export` 합니다.
2. 스타일을 사용하는 경우
    1. `import * as S from './styles’` 로 스타일을 주입
    2. `S.` Prefix를 사용하여 코드 간소화
        
        ```tsx
        <S.Wrapper>
        	{children}
        </S.Wrapper>
        ```
        

## 2. Git 브랜칭 전략

### 2.1 팀 브랜칭 전략

<img width="851" alt="image" src="https://github.com/user-attachments/assets/b331e387-f2b6-404d-b407-e266d4ec4169" />

- `main`  : Production에 배포되는 브랜치
- `develop` : Develop에 배포되는 브랜치
- `feature`
    - 이슈 종류에 따라 브랜치 경로 생성 후 작업
        - 브랜치명 컨벤션: `feature/{이슈종류}/{기능명}`
        
        이슈 종류
        
        | 이슈 종류 | 설명 | 예시 |
        | --- | --- | --- |
        | **feat** | 새로운 기능 구현 (페이지/컴포넌트/기능) | feat/implement-login-page |
        | **docs** | 문서 작성/수정 이슈 (README, 개발 문서 등) | docs/add-installation-guide |
        | **style** | CSS 수정, 스타일만 수정하는 이슈 | style/update-button-color |
        | **fix** | 발견된 버그 수정 이슈 | bug/fix-challenge-participation-error |
        | **chore** | 설정 파일 수정, 빌드 설정, 기타 자잘한 작업 | chore/add-eslint-config |
        | **infra** | 배포 및 서버 인프라 환경 설정 이슈 | infra/setup-vercel-deployment |
        | **refactor** | 코드 리팩토링 (기능 변화 없이 코드 품질 개선) | refactor/optimize-challenge-flow |
        | **test** | 테스트 코드 추가/수정 이슈 (unit, e2e 등) | test/add-login-unit-test |
    - 완성 후 반드시 develop에 **Pull Request (PR)** 생성 후 병합
        - **PR 병합을 위해서는 최소 1인의 Peer-Review 필수!!**
- `stage`
    - 실 서버 환경과 유사한 STAGE 서버에 배포
    - 운영 배포 전 최종 검증
- `hotfix`
    - 급한 이슈 발생 시 브랜치 생성
    - 브랜치명 컨벤션 : `hotfix/{이슈명}`
    - 이슈 해결 후 **반드시 PR 작성**
    - main에 병합 완료 후 필요한 경우 develop, stage에 반영

### 2.2 브랜치 흐름도

```
# 정상적 개발
feature/* → develop → stage → main

# 급한 오류 해결
hotfix → main
```

## 3. 코딩 컨벤션

### 3.1 파일, 폴더 컨벤션

파일과 폴더는 기본적으로`kebab-case` 로 작성합니다.

- HTTP 요청관련 파일 : `get-`, `update-`, `delete-` 등 **동사로 시작하는 접두사**를 붙입니다.
- 커스텀 훅 : **use 접두사**를 붙입니다.

라우팅 파일명은 next.js의 기본 설정인 `page.tsx`, `layout.tsx`로 설정합니다.

### 3.2 컴포넌트 기본 형식

1. Next.js 파일 구조의 `app`  레이어 파일
    
    라우팅을 담당하는 모든 파일은  `export default로 구성되어 하므로 아래` vscode snippet을 이용하여 생성합니다.
    

1. 1.을 제외한 모든 파일은 `default` 를 포함하지 않고 export하여 FSD 파일 구조의 `index.ts` 와 결합하여, 공개 API 형식으로 구성합니다.
    
    또한, `default export` 를 사용하지 않음으로써 import 형식이 자동 정리됩니다.
    

**Snippet 설정 및 사용 방법**

1. `{프로젝트 루트 경로}/.vscode` 폴더를 생성합니다.
2. `json.code-snippets` 파일을 생성하고, 아래 내용을 붙여 넣습니다.
    
    ```json
    {
      // export default 형식 스니핏 (Next.js 라우팅 컴포넌트)
      "Route Page Snippet (tsrcmp)": {
        "prefix": "tscmp",
        "body": [
          "import { ReactNode } from 'react';",
          "",
          "interface ${1:Component}Props {",
          "  className?: string;",
          "}",
          "",
          "const ${1:Component} = ({ className }: ${1:ComponentProps}): ReactNode => {",
          "  return (",
          "    <div className={className}>${1:Component}</div>",
          "  );",
          "};",
          "",
          "export default ${1:Component};",
        ],
        "description": "TypeScript React Component Template with fixed Component name",
      },
      // export 형식 스니핏 (Next.js 라우팅 외 컴포넌트)
      "React TypeScript Component (tscmp)": {
        "prefix": "tscmp",
        "body": [
          "import { ReactNode } from 'react';",
          "",
          "interface ${1:Component}Props {",
          "  className?: string;",
          "}",
          "",
          "export const ${1:Component} = ({ className }: ${1:Component}Props): ReactNode => {",
          "  return (",
          "    <div className={className}>${1:Component}</div>",
          "  );",
          "};",
        ],
        "description": "TypeScript React Component Template with Component name focus",
      },
    }
    
    ```
    
3. `tsrcmp`(export default 형식 스니핏) / `tscmp`(export 형식 스니핏)을 치고 Shift + Enter를 누르면 컴포넌트 형식이 구성됩니다.

### 3.3 식별자 컨벤션

1. 직관적으로 파악 가능한 식별자명을 사용하기 위해, 약어, 한글을 사용하지 않습니다.
2. 함수명은 어떤 기능을 하는 함수인지 함수명을 보고 알 수 있도록 선언합니다.
3. 배열은 복수형으로 선언
4. 파스칼 케이스 vs 카멜 케이스
    
    
    | 파스칼 케이스 (PascalCase) | 카멜 케이스 (camelCase) | UPPER_SNAKE_CASE |
    | --- | --- | --- |
    | 컴포넌트명 (`const PageComponent = () ⇒ {}`) | 변수명 (`const challenges = [challenge1,…]`) | 전역 변수 (`const DISCOUNT_RATE`) |
    | 인터페이스 - Props (`interface ComponentProps`) | 이벤트 핸들러 (`const handleSwipe = () ⇒ {}`) |  |
    | 타입 (`type Chanllenge = {}` ) |  |  |
5. props로 전달되는 이벤트 핸들러는 **“on” 접두사**는 붙입니다.
    
    ```tsx
    // ComponentA
    
    const clickPersonHandler = () => {};
    
    return <Person onClickPersonHandler = {clickPersonHandler} />
    ```
    

### **3.4 타입스크립트 컨벤션**

1. 모든 변수에는 타입을 선언합니다.
    - 타입 추론이 가능해도 선언하여 가독성을 높이도록 합니다.
        
        ```tsx
        const name : string = "hello";
        const isDone : boolean = false;
        ```
        
2. 명확한 타입 선언 및 사용을 위해 `any` 타입을 금지합니다. 
    
    ```json
    {
      "compilerOptions": {
        "noImplicitAny": true
      }
    }
    ```
    
3. never는 예외나 exhaustive check 용도
    
    ```tsx
    function assertNever(value: never): never {
      throw new Error(`Unexpected value: ${value}`)
    }
    ```
    
4. type 선언에는 접미사로 `—Type` 을 붙이도록 한다.
5. `undefined`와 `null` 명확한 차이를 두고 설계한다.
    
    
    | **항목** | undefined | null |
    | --- | --- | --- |
    | **의미** | 값이 **정의되지 않음** | 값이 **없음을 명시함** |
    | **기본값** | 변수 선언만 하고 값 안 주면 생김 | 개발자가 의도적으로 넣는 값 |
    | **용도** | “값을 아직 설정하지 않았음” | “비어 있음을 명확히 표현” |
    
    ```tsx
    // data가 아직 설정되지 않음
    interface {
    	data? : PostData 
    	data : PostData | undefined
    }
    ```
    
    ```tsx
    // data가 현재 비어있음
    interface {
    	data : PostData | null
    }
    ```
    

### 3.5 Emotion 컨벤션

- 객체가 아닌 template string 을 활용한다.
    
    ```tsx
    const textFieldCss = styled.div`
      font-size: 14px;
    `;
    ```
    

 

### 3.6 Tanstack-Query 컨벤션

- 관심사 분리를 위해, `queryFn` 은 별개의 파일로 관리한다.
- `useQuery`, `useMutation`으로 반환받는 데이터의 변수명은 사용하고자 하는 목적에 맞게 의미있는 변수명으로 변경합니다.
    
    ```tsx
    const {
      data: challengeList,
      isLoading: isChallengeListLoading,
      isError: isChallengeListError,
      error: challengeListError,
    } = useQuery({
      queryKey: ['challenges'],
      queryFn: fetchChallenges,
    });
    ```
    

## 4. Linting 컨벤션

### 4.1. Prettier (.prettierrc.json)

```tsx
{
  "printWidth": 120,            // 출력 길이 
  "tabWidth": 2,                // 탭 개수
  "semi": false,                // 문장 끝에 세미클론 출력 여부 
  "singleQuote": true,          // " or ' 사용 여부
  "jsxSingleQuote": true,       // JSX 내 속성 값에도 싱글 쿼트 사용 여부
  "trailingComma": "all",       // 여러 줄일 때 마지막 항목 뒤에도 ,(콤마) 붙임
  "bracketSpacing": true,       // 객체 리터럴 {} 내부에 공백 추가 여부
  "bracketSameLine": false,     // > 괄호를 다음 줄에 줄 바꿈할지 설정
  "jsxBracketSameLine": false, 
  "arrowParens": "avoid"        // 화살표 함수 괄호 생략 (avoid:생략)
}

```

### 4.2. Eslint

- **Import 순서 (simple-import-sort 기준 예시)**
    1. **내장 모듈** (예: fs, path)
    2. **외부 패키지** (예: react, next)
    3. **shared/** (공통 모듈)
    4. **entities/** (비즈니스 엔티티)
    5. **features/** (사용자 플로우)
    6. **상대경로** (./, ../)
- 사용 플러그인
    - `eslint-plugin-simple-import-sort`
    - `eslint-plugin-unused-imports`
- 예시 코드 (추후 변경 예정)
    
    ```tsx
    import simpleImportSort from 'eslint-plugin-simple-import-sort'
    import unusedImport from 'eslint-plugin-unused-imports'
    import { dirname } from 'path'
    import { fileURLToPath } from 'url'
    
    import { FlatCompat } from '@eslint/eslintrc'
    
    const __filename = fileURLToPath(import.meta.url)
    const __dirname = dirname(__filename)
    
    const compat = new FlatCompat({
      baseDirectory: __dirname,
    })
    
    const eslintConfig = [
      ...compat.extends('next/core-web-vitals', 'next/typescript'),
      { ignores: ['.next', '.lintstagedrc.js'] },
      {
        plugins: { 'simple-import-sort': simpleImportSort, 'unused-imports': unusedImport }, // 플러그인 추가
        rules: {
          // simpleImportSort
          'simple-import-sort/imports': [
            'error',
            {
              groups: [
                ['^node:', '^\\w'], // 1. node, builtin 모듈
                ['^react', '^@?\\w'], // 2. 외부 라이브러리 (react 관련 우선)
                ['^@app/', '^@entities/', '^@features/', '^@shared/', '^@public/'], // 3. 내부 alias 경로 - @app, @features 등
                ['^\\u0000', '^\\.\\.(?!/?$)', '^\\.'], // 4. 상대경로 import
                ['^.+\\.s?css$'], // 5. 스타일 import
              ],
            },
          ],
          'simple-import-sort/exports': 'error',
    
          // unusedImport
          'unused-imports/no-unused-imports': 'error',
          'unused-imports/no-unused-vars': [
            'warn',
            { vars: 'all', varsIgnorePattern: '^_', args: 'after-used', argsIgnorePattern: '^_' },
          ],
    
          // typescript
    
          // react-hooks
          'react-hooks/rules-of-hooks': 'error',
          'react-hooks/exhaustive-deps': 'warn',
    
          // 추가 규칙
          'no-console': ['warn', { allow: ['warn', 'error'] }],
          'prefer-const': 'error',
          '@typescript-eslint/no-explicit-any': 'error',
          '@typescript-eslint/no-implicit-any-catch': 'off', // 이걸 켜면 unknown 강제
          '@typescript-eslint/no-unused-vars': [
            'warn',
            { args: 'after-used', argsIgnorePattern: '^_', caughtErrors: 'none' },
          ],
          '@typescript-eslint/explicit-function-return-type': 'off',
          '@typescript-eslint/no-empty-interface': 'off', // 빈 인터페이스 허용
          '@typescript-eslint/no-empty-object-type': 'off', // 빈 객체 타입 허용
        },
      },
    ]
    
    export default eslintConfig
    
    ```
    

### 4.3 Husky

- Husky는 Git **Hook**을 쉽게 관리할 수 있게 해주는 도구로, **커밋, 푸시** 같은 Git 이벤트 전에 특정 스크립트를 실행할 수 있습니다.
    
    ```tsx
    pnpm husky add .husky/pre-commit "pnpm lint && pnpm format"
    ```
    

## 5. 반응형 디자인 지원 전략

- 기본 개발 화면 크기 고정
    - **가로 폭(width) : 430px**
    - **세로 길이(height) : 100dvh**
- “모바일 기준 화면”만 대응
- PC 환경에서는 화면 중앙에 고정 배치
    - 좌우 여백(margin: auto) 처리
    - 화면 크기 확대/축소 없이 모바일처럼 보여주기
- 추후 태블릿, 웹 환경 대응 예정

## 6. 브라우저 호환성

next.js 에서는 zero configuration 방법으로 브라우저 지원을 명시할 수 있습니다.

- Chrome 64+
- Edge 79+
- Firefox 67+
- Opera 51+
- Safari 12+

추가로 설정이 필요한 경우에는 다음과 같이 `package.json` 에 BrowserList를 적는 방법으로 명시합니다.

```json
{
  "browserslist": [
    "chrome 64",
    "edge 79",
    "firefox 67",
    "opera 51",
    "safari 12"
  ]
}
```

- 임시
    
    ## Polyfill
    
    - Leafresh 프로젝트는 Next.js 15버전을 사용
    - Next.js 15 버전은 `fetch`, `Promise`, `URL` 등의 핵심 기능은 자체적으로 polyfill이 가능하기 때문에 필요한 기능이 필요할 때만 자동으로 polyfill이 되도록 설계한다.
    - 위의 과정을 통해 전역으로 자동 적용되도록 한다.
    
    ```bash
    pnpm add core-js
    pnpm add -D @babel/preset-env
    ```
    
    ```tsx
    //next.config.mjs
    import { defineConfig } from 'next'
    
    export default defineConfig({
      webpack(config) {
        const originalEntry = config.entry;
        config.entry = async () => {
          const entries = await originalEntry();
          if (entries['main-app'] && !entries['main-app'].includes('./src/polyfills.ts')) {
            entries['main-app'].unshift('./src/polyfills.ts');
          }
          return entries;
        };
        return config;
      },
    });
    
    ```
    
    ```tsx
    //.babelrc
    {
      "presets": [
        [
          "@babel/preset-env",
          {
            "useBuiltIns": "usage",
            "corejs": {
              "version": 3,
              "proposals": true
            },
            "loose": true  // 번들 사이즈 감소(번들 최적화)
          }
        ],
        "next/babel"
      ]
    }
    ```
    
    ```tsx
    // src/polyfills.ts
    
    //배열 관련
    import 'core-js/es/array/includes';       // Array.prototype.includes
    import 'core-js/es/array/flat';            // Array.prototype.flat
    import 'core-js/es/array/flat-map';        // Array.prototype.flatMap
    
    //객체 관련
    import 'core-js/es/object/assign';         // Object.assign
    import 'core-js/es/object/entries';        // Object.entries
    import 'core-js/es/object/values';         // Object.values
    
    //문자열 관련
    import 'core-js/es/string/starts-with';    // String.prototype.startsWith
    import 'core-js/es/string/ends-with';      // String.prototype.endsWith
    import 'core-js/es/string/includes';       // String.prototype.includes
    import 'core-js/es/string/replace-all';    // String.prototype.replaceAll
    
    //데이터 구조
    import 'core-js/es/map';                   // Map
    import 'core-js/es/set';                   // Set
    
    // (선택적) 매우 구형 브라우저 대응할 때만 필요
    // import 'core-js/es/global-this';        // globalThis (필요 시만)
    
    ```
    
    ## SEO(임시)
    
    1. SEO 기본값 세팅
    
    ```tsx
    // src/app/seo/metadata.ts
    
    import type { Metadata } from 'next';
    
    export const defaultMetadata: Metadata = {
      title: 'Leafresh | 작은 실천, 큰 변화',
      description: 'Leafresh는 지속 가능한 삶을 위해 친환경 챌린지를 실천하고 공유하는 커뮤니티 플랫폼입니다.',
      keywords: ['Leafresh', '환경', '친환경', 'ESG', '지속가능성', '친환경 챌린지', '커뮤니티', '나뭇잎', '나뭇잎 상점'],
      openGraph: {
        title: 'Leafresh | 작은 실천, 큰 변화',
        description: 'Leafresh는 일상 속 친환경 활동을 기록하고 공유하는 공간입니다.',
        url: 'https://leafresh.site', // 실제 서비스 도메인
        siteName: 'Leafresh',
        images: [
          {
            url: '/og-image.png',
            width: 1200,
            height: 630,
            alt: 'Leafresh OpenGraph Image',
          },
        ],
        locale: 'ko_KR',
        type: 'website',
      },
      twitter: {
        card: 'summary_large_image',
        title: 'Leafresh | 작은 실천, 큰 변화',
        description: 'Leafresh에서 환경을 위한 작은 행동을 함께 기록하세요.',
        images: ['/og-image.png'],
      },
    };
    
    ```
    
    1. 각 페이지에 metadata 연결
    - 예시
    
    ```tsx
    import { defaultMetadata } from '@/app/seo/metadata';
    
    export const metadata = {//기본값 가져온 후, 필요한 값 override
      ...defaultMetadata,
      title: '게시글 목록 | Leafresh',
      description: 'Leafresh 커뮤니티에서 다양한 환경 챌린지 게시글을 만나보세요.',
    };
    
    export default function PostPage() {
      return (
        <GridBox>
          {/* 게시글 리스트 */}
        </GridBox>
      );
    }
    ```
    
    1. 동적 SEO 생성 - `generateMetadata()` 사용
    - 예시
    
    ```tsx
    import { defaultMetadata } from '@/app/seo/metadata';
    
    export async function generateMetadata({ params }: { params: { postId: string } }) {
      const res = await fetch(`https://api.leafresh.app/posts/${params.postId}`);
      const post = await res.json();
    
      return {
        title: `${post.title} | Leafresh`,
        description: post.content.slice(0, 80) + '...',
        openGraph: {
          images: [
            {
              url: post.imageUrl || '/og-image.png',
              width: 1200,
              height: 630,
            },
          ],
        },
      };
    }
    
    export default function ParticularPostPage() {
      return (
          {/* 게시글 상세 */}
      );
    }
    
    ```
    
    - robots.txt, sitemap 설정
    1. robots.txt 자동생성용 라이브러리 설치
        
        ```bash
        pnpm add next-sitemap
        ```
        
    2. `root`에 `next-sitemap.config.js` 파일 생성
    
    ```tsx
    /** @type {import('next-sitemap').IConfig} */
    module.exports = {
      siteUrl: 'https://leafresh.app', // 실제 운영 도메인
      generateRobotsTxt: true,          // robots.txt 자동 생성
      sitemapSize: 7000,                // (선택) sitemap 하나에 몇 개 URL 넣을지
      changefreq: 'daily',              // (선택) 페이지 업데이트 빈도 (Google에 힌트)
      priority: 0.7,                    // (선택) 페이지 우선순위
      exclude: ['/404', '/500'],        // (선택) 크롤링 금지할 경로
      robotsTxtOptions: {
        policies: [
          { userAgent: '*', allow: '/' },     // 모든 봇에게 모든 페이지 허용
        ],
      },
    };
    ```
    
    1. `pakage.json`에 빌드 스크립트 추가
    
    ```tsx
    {
      "scripts": {
        "postbuild": "next-sitemap"
      }
    }
    ```