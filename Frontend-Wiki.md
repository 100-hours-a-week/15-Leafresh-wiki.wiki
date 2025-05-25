# Leafresh Frontend Wiki

### [서비스 바로가기]()
[Frontend Repository](https://github.com/100-hours-a-week/15-Leafresh-FE)

<br />

## 목차
> - 🍀 [개발 일정](#개발-일정)
> - 🍀 [컨벤션 룰](#컨벤션-룰)
> - 🍀 [트러블 슈팅](#트러블-슈팅)
> - 🍀 [기술 스택](#기술-스택)
> - 🍀 [도메인 설계](#도메인-설계)
> - 🍀 [디자인 시스템](#디자인-시스템)
> - 🍀 [배포 환경 및 CI/CD 파이프라인](#배포-환경-및-CI/CD-파이프라인)
> - 🍀 [코드 품질 관리 도구](#코드-품질-관리-도구)
> - 🍀 [테스트 전략](#테스트-전략)

<br />

## 개발 일정
| 내용 | 기간 | 주요 작업 |
|------|------|-------------|
| MVP | 04/28 ~ 05/11 | MVP 기능 개발 |
| V2 | 05/12 ~ 06/22 | 리펙토링/고도화 및 마이페이지/상점 개발 [(위키 링크)](https://github.com/100-hours-a-week/15-Leafresh-wiki/wiki/Frontend:-%EC%8A%A4%ED%94%84%EB%A6%B0%ED%8A%B8%EB%B3%84-%EA%B0%9C%EB%B0%9C-%EC%9D%BC%EC%A0%95#v2) |

<br />

## 컨벤션 룰
### [컨벤션 노션 페이지 링크](https://aboard-teeth-ea5.notion.site/4-1dba0c19894d8004a489c21bc6e89208?pvs=4)
### [개발 표준 및 구조 설계 wiki 링크](https://github.com/100-hours-a-week/15-Leafresh-wiki/wiki/Frontend:-%EA%B0%9C%EB%B0%9C-%ED%91%9C%EC%A4%80-%EB%B0%8F-%EA%B5%AC%EC%A1%B0-%EC%84%A4%EA%B3%84)

### 코드 컨벤션 (Prettier & ESLint)
**네이밍 규칙**
| 항목       | 규칙 및 설명 |
|------------|-------------|
| 폴더       | 소문자, kebab-case 사용 |
| 파일       | - 라우팅 파일은 Next.js 기본 설정(page.tsx, layout.tsx) 사용 <br> - 컴포넌트 파일은 PascalCase 사용 <br> - 외 라이브러리 파일은 kebab-case 사용 |
| 커스텀 훅  | 파일 이름에 `use` 접두사 붙임 (예: useToggle.ts) |

**Prettier**
| 옵션               | 값        | 설명 |
|--------------------|-----------|-----|
| printWidth          | 120       | 출력 길이 |
| tabWidth            | 2         | 탭 개수 |
| semi                | false     | 문장 끝에 세미콜론 출력 여부 |
| singleQuote         | true      | " 또는 ' 사용 여부 (싱글쿼트 사용) |
| jsxSingleQuote      | true      | JSX 내 속성 값에도 싱글 쿼트 사용 여부 |
| trailingComma       | all       | 여러 줄일 때 마지막 항목 뒤에도 콤마(,) 붙임 |
| bracketSpacing      | true      | 객체 리터럴 {} 내부에 공백 추가 여부 |
| bracketSameLine     | false     | 닫는 괄호를 다음 줄로 줄바꿈할지 여부 |
| jsxBracketSameLine  | false     | JSX에서 닫는 괄호를 다음 줄로 줄바꿈할지 여부 |
| arrowParens         | avoid     | 화살표 함수 괄호 생략 여부 (avoid: 생략) |

**ESLint**
| 항목 | 설정 내용 |
|-----|--------|
| 기본 설정 |  |
| TypeScript 설정 |  |
| 글로벌 환경 |  |
| 무시 폴더 |  |
| 플러그인 |  |
| 커스텀 룰 |  |

### 깃 브랜치 전략
**기본 브랜치**
| 브랜치 | 설명 |
|------|-----|
| main | Production에 배포되는 브랜치 |
| develop | Develop에 배포되는 브랜치 |
| feature | 이슈 종류에 따라 브랜치 경로 생성 후 작업 |
| stage | 운영 배포 전 최종 검증하는 브랜치 |
| hotfix | 급한 이슈 발생 시 사용되는 브랜치 |


**작업 브랜치 네이밍 규칙**
| 브랜치 타입 | 네이밍 패턴 |
|----------|----------|
| 새로운 기능 구현 | feature/이슈내용 |
| 버그 수정 | bug/이슈내용 |
| 코드 리팩토링 | refactor/이슈내용 |
| 스타일 수정 | style/이슈내용 |
| 문서 작성/수정 이슈 | docs/이슈내용 |
| 설정 파일 수정, 빌드 설정, 기타 | chore/이슈내용 |
| 테스트 코드 추가/수정 이슈 | text/이슈내용 |
| 배포 및 서버 인프라 환경 설정 | infra/이슈내용 |
- 완성 후 반드시 develop에 **Pull Request (PR)** 생성 후 병합
    - **PR 병합을 위해서는 최소 1인의 Peer-Review 필수**


### 커밋 메세지
| 커밋 유형 | 설명 |
| --- | --- |
| feat |  |
| fix |  |
| docs |  |
| style |  |
| refactor |  |
| test |  |
| chore |  |
| design |  |
| comment |  |
| rename |  |
| remove |  |
| BREAKING CHANGE |  |
| HOTFIX |  |

### PR 컨벤션
예시: Feature - 메인 페이지 UI 구현
| 태그 | 의미 | 설명 |
| --- | --- | --- |
| 코드 구조 개선 | |  |
| 성능 개선 | |  |
| 코드/파일 제거 | |  |
| 버그 수정 | |  |
| 긴급 수정 | |  |
| 기능 추가 | |  |
| UI/스타일 수정 | |  |
| 변경 사항 되돌리기 | |  |
| 브랜치 병합 | |  |
| 주석 추가/수정 | |  |
| DB 관련 변경 | |  |

<br />

## 트러블 슈팅
- [1. 트러블 슈팅 제목](링크)

<br />

## 기술 스택 

### [PDF문서 다운로드 링크](https://github.com/user-attachments/files/19788862/default.pdf)
### [깃허브 Wiki 링크](https://github.com/100-hours-a-week/15-Leafresh-wiki/wiki/Frontend:-%EA%B8%B0%EC%88%A0-%EC%84%A0%EC%A0%95-%EB%B0%8F-%ED%83%80%EB%8B%B9%EC%84%B1-%EB%B6%84%EC%84%9D)

| 종류 | 분류 | 상세 기술명 | 버전 |
| --- | --- | --- | --- |
| 언어 |  | Typescript | 5.4.5 |
| 메인 라이브러리 / 프레임워크  |  | next.js | 15.3/0 |
| 스타일링 도구  |  | Emotion  | 11.14.0 |
| 데이터 페칭 및 캐싱  |  | Tanstack Query | 5.74.3 |
| 모듈 번들러 |  | Webpack (prod), Turbopack(dev) | 5, 2 |
| 전역 상태 관리 |  | zustand | 5.0.3 |
| UI 라이브러리 | 컴포넌트 라이브러리 | Chakra-UI | 3.16.0 |
|  | 아이콘 라이브러리 | LucideIcon | 0.488.0 |
|  | 테스팅 라이브러리 | Vitest, React-Testing Library | 3.1.1, 16.3.0 |
| 패키지 관리 도구  |  | pnpm  | 10.8.1 |
| 자바스크립트 유틸 라이브러리 |  | es-toolkit | 1.35.0 |
| 날짜 / 시간처리 |  | date-fns | 4.1.0 |
| 폼 유효성 검사 |  | React-Hook-Form | 7.55.0 |
| 스키마 기반 유효성 검사 |  | zod | 3.24.3 |
| 개발환경 | 정적 분석 도구 | eslint | 9.24.0 |
|  | 코드 포메터 | prettier | 3.5.3 |
|  | Git Hook 관리 도구 | husky | 9.1.7 |

<br />

## 도메인 설계

### 각 도메인별 설계

| 도메인       | 내용             | 링크 |
|--------------|------------------|------|
| 공통 도메인  | URL, 공통 기능, 레이아웃 설정 | [공통 도메인 Wiki 링크](https://github.com/100-hours-a-week/15-Leafresh-wiki/wiki/Frontend:-Common-Domain-Tech-Spec) |
| 회원 도메인  | 회원 가입, 로그인, 회원 관련 기능 | [회원 도메인 Wiki 링크](https://github.com/100-hours-a-week/15-Leafresh-wiki/wiki/Frontend:-Member-Domain-Tech-Spec) |
| 챌린지 도메인 | 모든 챌린지 관련  | [챌린지 도메인 Wiki 링크](https://github.com/100-hours-a-week/15-Leafresh-wiki/wiki/Frontend:-Challenge-Domain-Tech-Spec) |
| 게시판 도메인 | 게시글 및 게시판 관련 | [게시판 도메인 Wiki 링크](https://github.com/100-hours-a-week/15-Leafresh-wiki/wiki/Frontend:-Post-Domain-Tech-Spec) |
| 나뭇잎 상점 도메인 | 나뭇잎 상점 관련 | [나뭇잎 상점 도메인 Wiki 링크](https://github.com/100-hours-a-week/15-Leafresh-wiki/wiki/Frontend:-Store-Domain-Tech-Spec) |
| 챗봇 도메인  | 챗봇 기능 관련 | [챗봇 도메인 Wiki 링크](https://github.com/100-hours-a-week/15-Leafresh-wiki/wiki/Frontend:-Chatbot-Domain-Tech-Spec) |
<br />

## 디자인 시스템
- [1. 컬러 시스템](링크)
- [2. 폰트 시스템](링크)
- [3. 컴포넌트 구조](링크)
