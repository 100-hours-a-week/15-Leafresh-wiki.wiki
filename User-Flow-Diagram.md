# Leafresh 유저 플로우 다이어그램

### [(온라인 링크)](https://app.diagrams.net/#G1_3Hz71NW60UlKSBzWbi4rvM6fqqiTTgN%23%7B%22pageId%22%3A%22BdeZ-24moauJrVf5ZvXk%22%7D)

Leafresh 유저 플로우 다이어그램은 헤더를 중심으로 구성되었습니다.

<img width="547" alt="image" src="https://github.com/user-attachments/assets/62f64f46-dba0-4632-aa7d-3baaad49ed98" />

<br/>

<img width="313" alt="image" src="https://github.com/user-attachments/assets/169aa37c-4ad2-4f67-8b6f-61f4b3164068" />


메인페이지에서 시작하여, 헤더 버튼을 클릭하였을때의 라우팅 기준으로 작성되었습니다.

## 1. 서비스 설명

Leafresh 서비스는 친환경 챌린지를 생성 및 참여하는 서비스입니다.

인증 사진을 업로드하면 AI가 해당 이미지가 해당 챌린지에 올바른 이미지인지 판단하는 로직으로 진행됩니다.

서비스는 총 가지 도메인으로 분류됩니다.

1. 챌린지
2. 포스팅 (커뮤니티)
3. 상점

챌린지(1번) 및 게시글(2번)이 주서비스이며, 활동하며 얻는 재화를 통해 상점에서 물품을 구매할 수 있습니다.

## 2. 유저 플로우 차트 구성

각 도메인의 주요 기능은 다음과 같습니다.

> 각 기능별 영역을 **주황색**으로 구분하였습니다.
> 

### 1. **포스팅 (커뮤니티)**
    1. 게시글 CRUD
    
<img width="1361" alt="image" src="https://github.com/user-attachments/assets/5402260c-6696-48a6-b8f7-b70f290982e7" />

<br/>

### 2. 챌린지
    1. 개인 챌린지 (일일 퀘스트) 및 이벤트 챌린지(단체 챌린지의 종류중 하나로, 운영자가 주최하는 “단체 챌린지”의 하나)
    2. 단체 챌린지
        
        유저가 생성한 챌린지에 참여
        
    3. 챌린지 참여 (인증하기)
        
        
    4. 챗봇
        
        AI가 유저에게 챌린지를 추천하는 기능입니다.
        
    
<img width="1356" alt="image" src="https://github.com/user-attachments/assets/328d9988-92cb-49bd-8061-e8b501c74448" />

<br/>
    
### 3. 회원정보
    1. AI 피드백 받기
        
        유저의 활동 기록을 토대로 “친환경적 활동”을 얼마나 하고 있는지를 피드백해줍니다.
        
    2. 프로필 수정
    3. 생성한 챌린지 조회
    4. 상점 구매 목록 조회
    
    
<img width="1362" alt="image" src="https://github.com/user-attachments/assets/268d64f0-2f11-4be9-93c3-ed9d8d2670a4" />

<br/>

### 4. **상점**
    1. 타임딜 (특정 시간 할인 이벤트)
    2. 일반 상품 구매
    
<img width="1362" alt="image" src="https://github.com/user-attachments/assets/91eff293-be0c-4f2d-8e15-a0eeffc42fdf" />
