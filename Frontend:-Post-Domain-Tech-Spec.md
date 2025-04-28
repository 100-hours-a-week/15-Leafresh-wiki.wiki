## 배경 (background)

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
- **도메인 목표 (Objective):** 챌린지를 통해 환경에 대한 관심을 가진 사용자가 환경에 대한 활동이나 물건 등을 타 사용자들과 자유롭게 공유할 수 있는 커뮤니티 공간으로, 사용자 친화적인 UI를 통해 제공함으로써, 사용자를 유지한다.
- **핵심 결과**
    1. 게시글 목록 조회 시 SSR 기반으로 LCP 1.5초 이하 유지
    2. 게시글 생성/수정 시 에러율 1% 이하 유지
    3. 댓글/답글 포함된 UI 컴포넌트 재사용성 70% 확보

---

# **목표가 아닌 것 (Non-goals)**

- **웹 반응형(Responsive Web) 대응**
    
    모바일/PC 화면 크기에 따라 레이아웃을 최적화하는 작업은 이번 공통 도메인 구축 범위에 포함되지 않는다.
    
    현재 상태는 ‘기본 모바일 최적화’ 수준에 머무르며, 전면적인 반응형 대응은 추후 진행합니다.
    
- **추천 알고리즘 고도화 (단순 정렬까지만)**
- **비공개/비밀 게시글 (공개 글만)**
- **게시글 신고 기능 (운영자 페이지 이후 적용)**

# **설계 및 기술 자료 (Architecture and Technical Documentation)**

## **☑️** 주요 페이지 / 컴포넌트 구조

### **✅** 페이지(pages)

1. **`/posts` - 게시글 목록 페이지**
    - **기능:** 게시글 리스트 조회, 필터
    - 사용 컴포넌트
        - 공용 컴포넌트: `Input`, `Button`, `Toast`, `ConfirmModal`, `GridBox`
        - 일반 컴포넌트:
            - `PostCard` : 하나의 게시글 단위
            - `Filter`, `FilterGroup` : 필터링 버튼과 영역
        - 데이터 로딩 시점
            - 페이지 진입 시 `GET /api/posts` api 호출
            - 검색, 필터링도 `GET /api/posts`의 query 추가로 사용
        - 라우팅
            - 아무 페이지 → (사용자가 헤더의 포스팅 ‘클릭’) → `/posts`
2. **`/posts/create` - 게시글 생성**
    - **기능:** 제목/본문/태그 입력, 이미지 업로드, 입력받은 정보로 게시글 생성
    - 사용 컴포넌트
        - 공용 컴포넌트: `Input`, `ConfirmModal`, `Toast`, `TextArea`, `InfoIcon`, `Button`, `ImageInput`
        - 일반 컴포넌트: `HashTag`
    - 데이터 로딩 시점
        - 이미지 업로드 시  `POST /s3/images/presigned-url` , `PUT /s3/images` api 호출
        - 생성하기 버튼 클릭 시 `POST /api/posts` api 호출
    - 라우팅
        - `/posts` → (사용자가 게시글 생성 버튼이나 ‘+’ 버튼 클릭) → `/posts/create`
3. **`/posts/{id}` - 게시글 상세**
    - **기능:** 게시글 본문, 댓글 목록, 댓글 작성
    - 사용 컴포넌트
        - 공용 컴포넌트: `ConfirmModal`, `Carousel`, `Button`, `Input`
        - 일반 컴포넌트:
            - `Comment` - 댓글
            - `Reply`  - 답글
    - 데이터 로딩 시점
        - 페이지 진입 시 `GET /api/posts/{postId}` api와 `GET /api/posts/{postId}/comments` 호출
        - ‘삭제’ 버튼 클릭 시 `DELETE /api/posts/{postId}` api 호출
        - 좋아요 버튼 클릭 시 `POST /api/posts/{postId}/likes` , `GET /api/posts/{postId}/likes/count` api 호출
        - 댓글 작성 후 ‘등록’ 버튼 클릭 시 `POST /api/posts/{postId}/comments` api 호출
        - `Comment` 컴포넌트의 답글 클릭 → 답글 작성 후 ‘등록’ 버튼 클릭 시 `POST /api/posts/{postId}/comments/{commentId}/replies` api 호출
        - `Comment` 컴포넌트의 수정 버튼 클릭 → 댓글 수정 후 ‘등록’버튼 클릭 시 `PUT /api/posts/{postId}/comments/{commentId}` api 호출
        - `Comment` 컴포넌트의 ‘삭제’ 버튼 클릭 → 삭제 모달창 ‘확인’ 클릭 시 `DELETE /api/posts/{postId}/comments/{commentId}` api 호출
    - 라우팅
        - `/posts`  → `PostCard` 클릭 → `/posts/{id}`
4. **`/posts/modify` - 게시글 수정**
    - **기능:** 기존 게시글 수정
    - 사용 컴포넌트
        - 공용 컴포넌트: `Input`, `ConfirmModal`, `Toast`, `TextArea`, `InfoIcon`, `Button`, `ImageInput`
        - 일반 컴포넌트: `HashTag`
        - 데이터 로딩 시점
            - 페이지 진입 시 `GET /api/posts/{postId}` 호출 후 데이터 적재
            - 이미지 업로드 시  `POST /s3/images/presigned-url` , `PUT /s3/images` api 호출
            - ‘수정하기’ 버튼 클릭 시 `PATCH /api/posts/{postId}` api 호출
    - 라우팅
        - `/posts/{id}` → (사용자가 ‘수정’ 버튼 클릭) → `/posts/modify`
    - 주요 컴포넌트(Components)
        - `PostCard` - 게시글 미리보기 단위 컴포넌트
            - **개요 (Overview)**
                - **역할:** 게시글 목록 페이지(`/posts`)에서 개별 게시글 미리보기 카드를 렌더링하고, 썸네일/제목/미리보기/작성자/작성일/좋아요 수를 표시한다.
            - 디자인 시안
                
                ![image](https://github.com/user-attachments/assets/3484ed1c-6e6f-46df-a116-b17458f12618)
                
            - props & preview
            
            ```tsx
            interface PostCardProps<F extends (...args: any[]) => void> {
              postId: number;
              thumbnailUrl?: string;
              title: string;
              content: string;
              authorProfileUrl: string;
              authorNickname: string;
              likeCount: number;
              onClickCard: F;
            }
            ```
            
            - `postId` (required): 게시글의 고유 식별자
            - `thumbnailUrl`(optional): 게시글 썸네일 이미지의 URL
            - `title`(required): 게시글 제목
            - `content`(required): 게시글 본문 또는 본문 요약
            - `authorProfileUrl`(required): 작성자 프로필 이미지 URL
            - `authorNickname`(required): 작성자 닉네임
            - `likeCount`(required): 게시글에 달린 좋아요 수
            - `onClickCard`(required): 카드 클릭 시 호출되는 핸들러 함수
            - 사용 예시(Usage)
            
            ```tsx
            <PostCard
              postId={123}
              thumbnailUrl="/images/sample-thumbnail.jpg"
              title="제로웨이스트 플로깅 후기"
              content="오늘은 비가 와서 힘들었지만 보람찼어요."
              userProfileUrl="/profile/user1.jpg"
              userNickname="에코히어로"
              likeCount={15}
              onClickCard={(postId) => router.push(`/posts/${postId}`)}
            />
            ```
            
            - 내부 상태
                - isMine - 수정 삭제 버튼 유무를 위한 작성자 체크
            - 엣지 케이스
                - `thumbnailUrl`이 없을 경우 기본 썸네일 이미지(`/images/no-image.png`)를 표시
                - `userProfileUrl`이 없을 경우 기본 프로필 아이콘을 표시
                - 본문, 제목이 너무 길 경우 `ellipsis` 처리
            - 스타일링
                - 카드 전체 `cursor: pointer`로 처리
                - 반응형 시 썸네일 크기, 상품명 영역 등을 적절히 축소 표시
            - Storybook
                - Default 스토리: 기본 카드 렌더링
                - Zero Thumbnail 스토리: 썸네일 없는 경우
                - Zero Profile 스토리: 프로필 없는 경우
                - Long content 스토리: 긴 제목/본문 처리 시나리오
        - `Comment` - 게시글 댓글 컴포넌트
            - 개요 (Overview)
                - **역할:** 게시글 상세 페이지(`/posts/{id}`)에서 개별 댓글을 렌더링하고, 작성자 정보, 댓글 내용, 작성일을 표시하며, 답글 입력 및 등록 기능을 제공한다. 답글 입력창은 토글 방식으로 열고 닫을 수 있으며, 답글 목록도 함께 표시한다.
            - 디자인 시안
                
                ![image](https://github.com/user-attachments/assets/b166844a-7061-466b-83a1-8460cd616251)
                
            - props & interface
            
            ```tsx
            interface CommentProps {
              id: number;
              authorName: string;
              authorProfileUrl?: string;
              content: string;
              createdAt: string;
              replies: ReplyType[];
              onReplySubmit: (replyContent: string, commentId: number) => void;
            }
            
            ```
            
            - **`commentId` (required)**: 댓글의 고유 식별자
            - **`authorName` (required)**: 댓글 작성자의 이름입니다.
            - **`authorProfileUrl` (required)**: 댓글 작성자의 프로필 이미지 URL
            - **`content` (required)**: 댓글 본문 내용
            - **`createdAt` (required)**: 댓글 작성 일시
            - **`replies` (required)**: 댓글에 달린 답글 목록
            - **`onReplySubmit` (required)**: 답글 작성 시 호출되는 핸들러 함수
            (`(replyContent: string, commentId: number) => void`)
            - 내부 상태 & 이벤트
                - **`replyText`**: 현재 답글 입력창에 작성 중인 텍스트
                - **`isReplyToggle`**: 답글 입력창 열림/닫힘 여부
                - `isMine`- 수정 삭제 버튼 유무를 위한 작성자 체크
                - 답글 버튼 클릭 시 `isReplyToggle`을 `true`/`false`로 토글
                - 답글 작성 완료 시 `onReplySubmit(replyText, id)`를 호출하고, `replyText`를 초기화
            - 사용 예시
                
                ```tsx
                <Comment
                  id={55}
                  authorName="수면러버"
                  authorProfileUrl="/profile/eco_lover.png"
                  content="ㄹ라라랄랄랄라라라라"
                  createdAt="2025-04-27T14:00:00Z"
                  replies={[
                    {
                      id: 201,
                      authorName: "나도나도",
                      authorProfileUrl: "/profile/green_mate.png",
                      content: "릴ㄹ라리릴라라라",
                      createdAt: "2025-04-27T15:00:00Z",
                    },
                  ]}
                  onReplySubmit={(replyContent, commentId) => console.log(`답글: ${replyContent} for 댓글 ID: ${commentId}`)}
                />
                
                ```
                
            - 엣지 케이스
                - `authorProfileUrl`이 없는 경우 기본 프로필 이미지를 표시합니다.
                - 답글 내용이 비어있을 경우 등록 버튼을 비활성화하거나 에러 메시지를 표시합니다.
                - 답글 등록 요청 실패 시 사용자에게 에러 알림을 표시합니다.
            - 스타일링
                - 작성자 이름과 작성일은 상단에 나란히 작게 표시
                - 댓글 본문은 긴 텍스트는 자동 줄내림 처리
                - 답글 입력 창은 토글 방식으로 표시/숨김 전환
            - StoryBook
                - Default 스토리: 기본 댓글/답글 렌더링
                - Reply 스토리: 답글 입력창 열림
        - `Reply` - 답글 컴포넌트
            - **개요 (Overview)**
                - **역할:** 댓글(`Comment`)에 종속된 답글을 렌더링하며, 작성자 정보, 답글 본문, 작성일을 표시한다. 답글은 댓글보다 한 단계 들여쓰기 되어 시각적 위계를 나타낸다.
            - 디자인 시안
                
                ![image](https://github.com/user-attachments/assets/aa359bf5-09d6-46cc-b16e-0663d4d395b5)
                
            - props/interface
                
                ```tsx
                interface ReplyProps {
                  replyId: number;
                  authorName: string;
                  authorProfileUrl?: string;
                  content: string;
                  createdAt: string;
                }
                ```
                
                - **`id` (required)**: 답글의 고유 식별자
                - **`authorName` (required)**: 답글 작성자의 이름
                - **`authorProfileUrl` (optional)**: 답글 작성자의 프로필 이미지 URL
                - **`content` (required)**: 답글 본문 내용
                - **`createdAt` (required)**: 답글 작성 일시
            - 내부 상태
                - `isMine`- 수정 삭제 버튼 유무를 위한 작성자 체크
            - 사용 예시(Usage)
                
                ```tsx
                <Reply
                  id={201}
                  authorName="그린메이트"
                  authorProfileUrl="/profile/green_mate.png"
                  content="같이 참여하고 싶어요!"
                  createdAt="2025-04-27T15:00:00Z"
                />
                ```
                
            - 에러 처리 / 엣지 케이스
                - `authorProfileUrl`이 없는 경우 기본 아바타 이미지를 표시
            - 스타일링
                - 댓글(`Comment`) 대비 들여쓰기(`margin-left: 16px`)와 좌측 border line 적용
            - Storybook
                - Default 스토리: 기본 답글 렌더링

### ✅ SSR / CSR 적용 범위

| **페이지** | **URL** | **SSR / CSR** | **이유** |
| --- | --- | --- | --- |
| **게시글 목록** | `/posts` | CSR | 필터링, 검색값에 따라 정보를 가져오기 때문에 서버에서 페칭해서 가져오기보다 클라이언트 측에서 페칭 |
| **게시글 생성** | `/posts/create` | CSR | 가져올 데이터가 없음 |
| **게시글 상세** | `/posts/{id}` | SSR | 게시글 id를 통해 서버에서 페칭해서 가져올 수 있기 때문에 SSR 사용 |
| **게시글 수정** | `/posts/modify` | SSR + CSR | 게시글 id를 통해 게시글의 기존 내용을 가져오기 위해 SSR + 수정하는 과정에서 CSR 사용 |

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
        
- **호출 API 목록**
    - 게시글 상세 조회 - `GET /api/posts/{postId}`
    - 게시글 삭제 - `DELETE /api/posts/{postId}`
    - 댓글 목록 조회 (댓글 + 대댓글 포함) - `GET /api/posts/{postId}/comments`
    - 댓글 생성 - `POST /api/posts/{postId}/comments`
    - 댓글 수정 - `PUT /api/posts/{postId}/comments/{commentId}`
    - 댓글 삭제 - `DELETE /api/posts/{postId}/comments/{commentId}`
    - 대댓글 생성 - `POST /api/posts/{postId}/comments/{commentId}/replies`
    - 좋아요 추가/취소 - `POST /api/posts/{postId}/likes`
    - 좋아요 개수 조회 - `GET /api/posts/{postId}/likes/count`
    - 게시글 생성 - `POST /api/posts`
    - 이미지 업로드 시 presignedurl 발급 요청 api - `POST /s3/images/presignedurl`
    - s3에 업로드 - `PUT /s3/images`
    - 게시글 수정 - `PATCH /api/posts/{postId}`

### **✅** 상태 관리 전략

- **서버 데이터 캐싱키(Tanstack-Query) 및 `staleTime`, `gcTime`**
    
    
    | **내용** | **API EndPoint** | **queryKey** | **staleTime** | **gcTime** |
    | --- | --- | --- | --- | --- |
    | **게시글 전체 조회 (검색, 필터 포함)** | /api/posts | (input, filter) ⇒ [posts, input, filter] | 0  |  1000 * 60 * 5, // 5분 |
    | **게시글 상세 조회** | /api/posts/{postId} | (postId) ⇒ [posts, postId] | 0  |  1000 * 60 * 5, // 5분 |
    | **댓글 목록 조회 (댓글 + 대댓글 포함)** | /api/posts/{postId}/comments | (postId) ⇒ [posts, postId, comments] | 0  |  1000 * 60 * 5, // 5분 |
    | **좋아요 개수 조회** | /api/posts/{postId}/likes/count | (postId) ⇒ [posts, postId, likes] | 0  |  1000 * 60 * 5, // 5분 |
- **캐싱값 업데이트(`invalidateQuries`) 시점**
    
    
    | **내용** | **API EndPoint** | 업데이트시점 |
    | --- | --- | --- |
    | **게시글 전체 조회 (검색, 필터 포함)** | /api/posts | 전체 게시글의 정보가 바뀌는 경우
    1. 게시글 생성 - /api/posts
    
    2. 게시글 삭제 - /api/posts/{postId}
    
    3. 게시글 수정 - /api/posts/{postId}
    
    4. 좋아요/좋아요 취소 - 좋아요 추가/취소 - /api/posts/{postId}/likes |
    | **게시글 상세 조회** | /api/posts/{postId} | 게시글의 데이터가 바뀌는 경우
    
    1. 게시글 수정 - /api/posts/{postId} |
    | **댓글 목록 조회 (댓글 + 대댓글 포함)** | /api/posts/{postId}/comments | 댓글 목록이 바뀌는 경우
    
    1. 댓글 생성 - /api/posts/{postId}/comments
    
    2. 댓글 수정 - /api/posts/{postId}/comments/{commentId}
    
    3. 댓글 삭제 - /api/posts/{postId}/comments/{commentId}
    
    4. 대댓글 생성 - /api/posts/{postId}/comments/{commentId}/replies |
    | **좋아요 개수 조회** | /api/posts/{postId}/likes/count | 좋아요/좋아요 취소 시
    
    좋아요 추가/취소 - /api/posts/{postId}/likes |

## **☑️ 라우팅 (Routing)**

- Next.js의 File-based Routing 사용
- 게시글 작성/수정 완료 시 → 해당 게시글의 `/posts/{id}`로 이동
- 인가 필요한 페이지는 접근 제어 및 페이지 이동
    - `/login`으로 이동

## **☑️ 폼 처리 및 유효성 검증 (Forms & Validation)**

- **React Hook Form + Zod** 조합을 사용하여 유효성 검증 구현
    - `useForm` 훅을 각 페이지에서 최상단에서 정의하여 전체 폼 상태 관리
    - 비밀번호 입력, 인증코드 입력 등은 각 컴포넌트에서 `useFormContext()` 사용
    - `Controller`는 커스텀 컴포넌트와 연결이 필요한 경우에만 사용
- **클라이언트 측 유효성 검증**
    - `z.string().min(1, "제목은 필수 항목입니다.").max(100, "제목은 100자 이내만 가능합니다.")` 와 같이 Zod 스키마 기반으로 규칙 설정 및 유효성 검증
    - `blur` 또는 `onChange` 시점 선택하여 실시간 검증 또는 제출 시 최종 검증 선택
- **서버 측 유효성 검증 반영**
    - `react-query`의 `onError` 콜백에서 메시지를 가공하여 상태에 반영
        - 게시글 생성 실패
        
        →  서버에서 반환한 메시지를 받아 사용자에게 안내
        
- **오류 메시지 표시 규칙**
    - 각 입력 필드 하단에 빨간색의 helper text 형태로 렌더링
        - 제목
            - 제목은 필수 입력 항목입니다.
            - 공백만 입력할 수 없습니다.
        - 본문
            - 본문은 필수 입력 항목입니다.
            - 공백만 입력할 수 없습니다.
        - 해시태그
            - 이미 추가된 해시태그입니다.
            - 내용을 입력해주세요.
        - 이미지
            - 지원하지 않는 이미지 형식입니다.
            - 이미지 용량은 최대 5mb까지 가능합니다.
            - 최대 10장만 가능합니다.

# **함께 논의하고 싶은 내용 (Open Questions) (Optional)**

- [ ]  대댓글 UI 구축 방법 (추상화 컴포넌트 작성 방법)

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