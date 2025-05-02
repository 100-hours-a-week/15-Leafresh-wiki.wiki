


## 1. 폴더 구조

### 1.1 FSD (Featured-Sliced Design) 구조

- **페이지/기능 단위**로 폴더를 쪼갠다.
- **“사용자 경험 흐름”** 을 기준으로 개발하고 관리한다.
- 하나의 기능(Feature)이 **필요한 모든 것**(컴포넌트, API, 상태, 타입 등)을 자기 폴더 안에 **자급자족**한다.

```
src/
├── app/              # Next.js 앱 라우터 
│   ├── layout.tsx
│   └── page.tsx
│
├── shared/           # 프로젝트 전체 공통 모듈
│   ├── constants/      # 도메인 공통 상수
│   ├── hooks/          # 재사용 가능한 React Hooks
│   ├── styles/         # 글로벌 및 공통 스타일 파일
│   ├── config/         # 환경 설정, SEO 설정 등
│   ├── lib/            # 범용 유틸리티 함수
│   └──── api/          # 공통 API 클라이언트 (fetcher, axios 인스턴스 등)
│   ├── types/          # 전역 타입/인터페이스
│   └── components/     # 공통 UI 컴포넌트 (Button, Modal 등)
│
├── entities/         # 비즈니스 핵심 엔티티 단위
│   ├── member/         # 사용자
│   ├── challenge/      # 챌린지
│   ├── post/           # 게시판
│   ├── store/          # 상점
│   └── chatbot/        # 챗봇
│
├── features/         # 기능 단위 폴더 (페이지/사용자 플로우 중심)
│   ├── auth/           # 로그인, 회원가입, 소셜로그인
│   ├── mypage/         # 마이페이지 관련 화면 + 기능
│   ├── challenge/      # 챌린지 메인/참여/인증/생성 등
│   ├── chatbot/        # 챗봇 추천 기능
│   ├── post/           # 포스팅 목록/작성/상세
│   ├── store/          # 나뭇잎 상점 (아이템 구매)
│

├── middleware.ts     # Next.js 미들웨어
├── package.json
├── tsconfig.json
└── ...
```

[Sprint 3-1주차]

- 프로젝트 세팅
- 로그인, 회원가입
- 공통 기능 개발 (컴포넌트, 커스텀 훅, 래퍼)

[Sprint 3-2주차]

- 추가 공통 기능 개발
- 챌린지 서비스 구현
- 챗봇 구현

[Sprint 3-2주차]

## 2. Git 브랜칭 전략

### 2.1 팀 브랜칭 전략

![image](https://github.com/user-attachments/assets/7bfff4ee-8ca0-4cea-b324-a4f6b8833c7e)

- `main`  : Production에 배포되는 브랜치
- `develop` : Develop에 배포되는 브랜치
- `feature`
    - 이슈종류에 따라 브랜치 경로 생성 후 작업
        - 브랜치명 컨벤션: `feature/{이슈종류}/{기능명}`
        
        이슈 종류
        
        | 이슈 종류 | 설명 | 예시 |
        | --- | --- | --- |
        | **feat** | 새로운 기능 구현 (페이지/컴포넌트/기능) | feat/implement-login-page |
        | **docs** | 문서 작성/수정 이슈 (README, 개발 문서 등) | docs/add-installation-guide |
        | **style** | CSS 수정, 스타일만 수정하는 이슈 | style/update-button-color |
        | **bug** | 발견된 버그 수정 이슈 | bug/fix-challenge-participation-error |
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

1. 폴더: **소문자**, kebab-case
2. 파일
    
    라우팅 파일은 next.js의 기본 설정인 `page.tsx`, `layout.tsx`로 설정합니다.
    
    - 컴포넌트 : PascalCase
    - 외 라이브러리 파일 : kebab-case
        - 커스텀 훅 파일 : **use 접두사**를 붙입니다.

### 3.2 컴포넌트 기본 형식

프로젝트 내의모든 컴포넌트의 형식을 통일화하기 위해 IDE의 Snippet을 활용합니다.

**사용 방법**

1. `{프로젝트 루트 경로}/.vscode/json.code-snippets` 폴더를 생성합니다.
2. 다음 내용을 붙여넣습니다.
    
    ```tsx
    {
      "TypeScript Component Convention": {
        "scope": "javascript,typescript,javascriptreact,typescriptreact",
        "prefix": ["tscmp"],
        "body": [
          "import { cn } from '@lib/utils/utils';",
          "import { ReactNode } from 'react';",
          "",
          "interface ${1:ComponentName}Props {",
          "  className?: string;",
          "  $2",
          "}",
          "",
          "const ${1:ComponentName} = ({ className }: ${1:ComponentName}Props): ReactNode => {",
          "  return (",
          "    <div className={cn(className)}>${1:ComponentName}</div>",
          "  );",
          "};",
          "",
          "export default ${1:ComponentName};"
        ],
        "description": "React Functional Component with TypeScript including className prop and cn utility"
      }
    }
    ```
    
3.  Typescript Component를 의미하는 `tscmp` + ENTER를 하면 아래 컴포넌트 형식을 사용할 수 있습니다.

```tsx
import { ReactNode } from 'react'

interface ComponentNameProps {
  className?: string
}

const ComponentName = ({ className }: ComponentNameProps): ReactNode => {
  return <div className={className}>ComponentName</div>
}

export default ComponentName

```

### 3.3 식별자 컨벤션

1. 직관적으로 파악 가능한 식별자명을 사용하기 위해, 약어, 한글을 사용하지 않습니다.
2. 함수명은 어떤 기능을 하는 함수인지 함수명을 보고 알 수 있도록 선언합니다.
3. 배열은 복수형으로 선언
4. 파스칼 케이스 vs 카멜 케이스
    
    
    | 파스칼 케이스 (PascalCase) | 카멜 케이스 (camelCase) | UPPER_SNAKE_CASE |
    | --- | --- | --- |
    | 컴포넌트명 (`const PageComponent = () ⇒ {}`) | 변수명  | 전역 변수 (`const DISCOUNT_RATE`) |
    | 인터페이스 - Props (`interface ComponentProps`) | 이벤트 핸들러 (`const swipeHandler = () ⇒ {}`) |  |
    | 타입 (`type ChanllengeType = {}` ) |  |  |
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
    // eslint.config.mjs
    
    import eslintPluginPrettierRecommended from 'eslint-plugin-prettier/recommended'
    import tseslint from 'typescript-eslint'
    import pluginImport from 'eslint-plugin-import'
    import pluginSimpleImportSort from 'eslint-plugin-simple-import-sort'
    import pluginUnusedImports from 'eslint-plugin-unused-imports'
    import pluginReactHooks from 'eslint-plugin-react-hooks'
    
    /** @type {import('eslint').Linter.FlatConfig[]} */
    export default [
      // 기본 환경 설정
      {
        files: ['**/*.{js,ts,jsx,tsx}'],
        languageOptions: {
          ecmaVersion: 'latest',
          sourceType: 'module',
        },
        linterOptions: {
          reportUnusedDisableDirectives: true,
        },
      },
    
      // TypeScript 설정
      ...tseslint.config({
        strict: true,
        tsconfigPath: './tsconfig.json',
      }),
    
      // React Hooks 설정
      {
        plugins: { 'react-hooks': pluginReactHooks },
        rules: {
          'react-hooks/rules-of-hooks': 'error',
          'react-hooks/exhaustive-deps': 'warn',
        },
      },
    
      // Import 정렬
      {
        plugins: { 'simple-import-sort': pluginSimpleImportSort },
        rules: {
          'simple-import-sort/imports': 'error',
          'simple-import-sort/exports': 'error',
        },
      },
    
      // Unused imports 정리
      {
        plugins: { 'unused-imports': pluginUnusedImports },
        rules: {
          'unused-imports/no-unused-imports': 'error',
          'unused-imports/no-unused-vars': [
            'warn',
            { vars: 'all', varsIgnorePattern: '^_', args: 'after-used', argsIgnorePattern: '^_' },
          ],
        },
      },
    
      // Prettier 연동
      eslintPluginPrettierRecommended,
    
      // 추가 규칙 커스터마이징
      {
        rules: {
          'no-console': ['warn', { allow: ['warn', 'error'] }],
          'prefer-const': 'error',
          '@typescript-eslint/no-explicit-any': 'error',
          '@typescript-eslint/explicit-function-return-type': 'off',
        },
      },
    ]
    
    ```
    

### 4.3 Husky

- Husky는 Git **Hook**을 쉽게 관리할 수 있게 해주는 도구로, **커밋, 푸시** 같은 Git 이벤트 전에 특정 스크립트를 실행할 수 있습니다.
    
    ```tsx
    pnpm husky add .husky/pre-commit "pnpm lint && pnpm format"
    ```
    

## 5. 반응형 디자인 지원 전략

- 기본 개발 화면 크기 고정
    - **가로 폭(width) : 390px**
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


<details>
<summary><strong>임시 - Polyfill & SEO</strong></summary>

## Polyfill

- Leafresh 프로젝트는 Next.js 15버전을 사용  
- Next.js 15 버전은 `fetch`, `Promise`, `URL` 등의 핵심 기능은 자체적으로 polyfill이 가능하기 때문에 필요한 기능이 필요할 때만 자동으로 polyfill이 되도록 설계한다.  
- 위의 과정을 통해 전역으로 자동 적용되도록 한다.

```bash
pnpm add core-js
pnpm add -D @babel/preset-env
ts
복사
편집
// next.config.mjs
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
json
복사
편집
// .babelrc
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
        "loose": true
      }
    ],
    "next/babel"
  ]
}
ts
복사
편집
// src/polyfills.ts

// 배열
import 'core-js/es/array/includes';
import 'core-js/es/array/flat';
import 'core-js/es/array/flat-map';

// 객체
import 'core-js/es/object/assign';
import 'core-js/es/object/entries';
import 'core-js/es/object/values';

// 문자열
import 'core-js/es/string/starts-with';
import 'core-js/es/string/ends-with';
import 'core-js/es/string/includes';
import 'core-js/es/string/replace-all';

// 데이터 구조
import 'core-js/es/map';
import 'core-js/es/set';

// 구형 브라우저 대응 (선택)
// import 'core-js/es/global-this';
SEO (임시)
1. SEO 기본값 세팅
ts
복사
편집
// src/app/seo/metadata.ts
import type { Metadata } from 'next';

export const defaultMetadata: Metadata = {
  title: 'Leafresh | 작은 실천, 큰 변화',
  description: 'Leafresh는 지속 가능한 삶을 위해 친환경 챌린지를 실천하고 공유하는 커뮤니티 플랫폼입니다.',
  keywords: ['Leafresh', '환경', '친환경', 'ESG', '지속가능성', '친환경 챌린지', '커뮤니티', '나뭇잎', '나뭇잎 상점'],
  openGraph: {
    title: 'Leafresh | 작은 실천, 큰 변화',
    description: 'Leafresh는 일상 속 친환경 활동을 기록하고 공유하는 공간입니다.',
    url: 'https://leafresh.site',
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
2. 각 페이지에 메타데이터 연결
ts
복사
편집
import { defaultMetadata } from '@/app/seo/metadata';

export const metadata = {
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
3. 동적 SEO 생성 - generateMetadata()
ts
복사
편집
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
    <div>
      {/* 게시글 상세 */}
    </div>
  );
}
4. robots.txt, sitemap 설정
1. 라이브러리 설치
bash
복사
편집
pnpm add next-sitemap
2. 설정 파일 생성 (next-sitemap.config.js)
js
복사
편집
/** @type {import('next-sitemap').IConfig} */
module.exports = {
  siteUrl: 'https://leafresh.app',
  generateRobotsTxt: true,
  sitemapSize: 7000,
  changefreq: 'daily',
  priority: 0.7,
  exclude: ['/404', '/500'],
  robotsTxtOptions: {
    policies: [
      { userAgent: '*', allow: '/' },
    ],
  },
};
3. package.json에 postbuild 스크립트 추가
json
복사
편집
{
  "scripts": {
    "postbuild": "next-sitemap"
  }
}```
</details>