# Leafresh 모델 API 설계 보고서 

> 모델의 역할과 API 설계 목적에 대해 현재 위키 페이지에서 확인해보실 수 있습니다. <br /> 간단한 시퀀스 다이어그램과 요청/응답 예시에 대해서 작성해두었으며, 자세한 API 설명 및 예외 처리는 아래 구글 스프레드시트를 통해서 확인 가능합니다.
> <br /> [AI API - Google SpreadSheets Link](https://docs.google.com/spreadsheets/d/14gA2-6euYVBmGb_XkqsvtFne1Jb0YFN22uyRBRz0dMQ/edit?usp=sharing)

<br>

## API 설계 목적

### 1. 챌린지 이미지 인증
Leafresh는 사용자가 챌린지에 참여하고 실천하는 과정을 인증 사진으로 남기도록 유도합니다. <br />
하지만, 이 사진이 정말 챌린지 조건을 충족하는지 일일이 판단하기는 역부족입니다. <br />

저희는 이를 'AI에게' 맡기기로 했습니다. 따라서 AI 모델은 다음과 같은 역할을 수행합니다. <br />
- 사용자가 업로드한 이미지가 올바른 챌린지 행동인지를 판단
- 판단 결과를 BE로 다시 전달 -> UI 반영 (FE)
- 비동기 처리로 사용자 경험을 방해하지 않음 

[1️⃣ 이미지 인증 모델 API 설계](#1️⃣-이미지-인증-모델-API-설계)

<br>

### 2. 사용자 맞춤형 챌린지 추천 챗봇
Leafresh의 챌린지 추천은 단순한 키워드 매칭이 아닙니다. <br />
저희는 사용자의 생활 패턴, 관심사, 환경적 태도를 반영하여 개인 맞춤형 챌린지를 추천하는 챗봇을 설계했습니다. <br />

챗봇은 다음과 같은 방식으로 동작합니다.  
- 사용자가 자신의 생활 패턴, 관심사, 환경적 태도를 선택
- 챗봇은 해당 정보를 기반으로 사용자에게 어울리는 챌린지를 추천
- 이후, 자유 채팅 기능이 활성화되어서 사용자가 챌린지 관련 질문을 입력하면 챗봇이 자연어 응답으로 답변을 제공

[2️⃣ 챌린지 추천 챗봇 API 설계](#2️⃣-챌린지-추천-챗봇-API-설계)

<br>

### 3. 무분별한 챌린지 생성 검열 모델 
Leafresh는 사용자가 자유롭게 단체 챌린지를 생성할 수 있도록 설계되어 있지만, <br />
동일한 주제와 목적을 가진 챌린지들이 반복적으로 생성되는 문제가 있을 것으로 예상됩니다. <br />
이는 서비스의 품질과 참여율에 영향을 미친다고 판단하여, 이를 방지하기 위해서 챌린지 생성 요청 시 AI 기반 검열 모델을 설계했습니다. <br />

LLM 모델이 챌린지 이름과 내용을 파악하고, 중복 여부를 판단합니다. 모델은 다음과 같은 방식으로 동작합니다.
- 사용자가 단체 챌린지 생성을 요청
- LLM이 기존 챌린지 목록과 비교하여 이름 또는 의미가 유사한 챌린지가 존재하는지 판단
- 유사한 챌린지가 이미 존재하는 경우 아래와 같이 응답 반환
     - 날짜가 겹치지 않으면 : 생성 가능
     - 날짜가 겹친다면 : 생성 불가능 
- 검열 결과는 BE를 통해 사용자에게 전달 -> 중복 없이 유의미한 챌린지만 등록되도록 설계 

[3️⃣ 무분별한 챌린지 생성 검열 모델 API 설계](#3️⃣-무분별한-챌린지-생성-검열-모델-API-설계)

<br>

### 4. 사용자 참여 기반 주간 피드백 생성 모델
Leafresh는 단순한 인증과 리워드 시스템을 넘어서 <br />
사용자의 실천이 어떤 방향으로 나아가고 있는지를 스스로 점검할 수 있도록 주간 피드백 기능을 제공합니다. <br />
AI는 사용자의 챌린지 참여 이력을 바탕으로 간단한 주간 활동을 요약합니다. <br />

이 기능은 사용자의 실천 지속률을 높이고, 챌린지 참여를 '마무리'하는 역할을 수행합니다. 모델의 동작은 다음과 같습니다.
- 사용자가 마이페이지에서 주간 피드백 요청
- BE로부터 받은 사용자 일주일 데이터를 기반으로 AI가 참여 여부 분석
- 일주일간 챌린지 실천에 대한 피드백 생성 -> 결과 전송

[4️⃣ 사용자 참여 기반 주간 피드백 생성 모델](#4️⃣-사용자-참여-기반-주간-피드백-생성-모델)

<br>
<br>

## 1️⃣ 이미지 인증 모델 API 설계

> 관리자가 모든 인증 이미지를 일일이 검토해야하는 부담을 줄이고, <br /> 챌린지와 무관한 이미지를 업로드하는 부정행위를 자동으로 걸러낼 수 있습니다.

<img width="700" alt="image" src="https://github.com/user-attachments/assets/7c603543-ab1d-4beb-9f5b-cc3adb66e4ef" />

n | Note | Method | Endpoint | Role
-- | -- | -- | -- | --
1 | 사진 인증 : BE → AI | POST | /ai/image/verification | 이미지 인증 요청 전송 (이미지 포함)

요청 예시
<pre>
application/json

{
   "verificationId": 1,
   "type": "PERSONAL", // or "GROUP"
   "imageUrl" : "S3 Image URL",      
   "memberId" : 12345, 
   "challengeId" : 123,
   "date" : "2025-04-14",
   "challengeName" : "string"
}
</pre>

설명 (전체 필수)
- verificationId : `Long`
- type : `String`
- imageUrl : `String`
- memberId : `Integer`
- challengeId : `Integer`
- date : `Date`
- challengeName : `String`

응답 예시
<pre>
{
   "status" : 202,
   "message" : "이미지 인증 요청이 정상적으로 접수되었습니다. 결과는 추후 콜백으로 전송됩니다.",
   "data" : null
}
</pre>

<br>

n | Note | Method | Endpoint | Role
-- | -- | -- | -- | --
2 | 인증 결과 : <br> AI → BE | POST | /api/verifications/{verificationId}/result | AI의 인증 결과 콜백 수신 <br> (모델 추론 결과 반환)

요청 예시
<pre>
application/json

{
   "type": "PERSONAL", // or "GROUP"
   "memberId" : 12345,
   "challengeId" : 123,
   "date" : "2025-04-14",
   "result" : true
}
</pre>

설명 (전체 필수)
- type : `String`
- memberId : `Integer`
- challengeId : `Integer`
- date : `Date`
- result : `Boolean`
     - true : 인증 성공
     - false : 인증 실패

응답 예시
<pre>
{
  "status": 200,
  "message": "인증 결과 수신 완료",
  "data": null
}
</pre>

<br>
<br>

## 2️⃣ 챌린지 추천 챗봇 API 설계

> 사용자가 관심사에 맞는 챌린지를 직접 탐색해야하는 번거로움을 줄이고, <br /> 개인화된 추천을 통해 참여 동기를 높일 수 있습니다.

<img width="650" alt="image" src="https://github.com/user-attachments/assets/8e8c4812-c0f6-4ab6-bd36-758fafccaf70" />

n | Note | Method | Endpoint | Role
-- | -- | -- | -- | --
3 | 선택된 카테고리를 기준으로 <br /> 챌린지 리스트 제공 <br /> : BE → AI | POST | /ai/chatbot/recommendation/base-info | 선택 기반 챌린지 추천

요청 예시
<pre>
application/json

{
  "memberId" : 12345,
  "location": "도시",
  "workType": "사무직",
  "category": "제로웨이스트"
}
</pre>

설명 (전체 필수)
- memberId : `Integer`
- location : `String`
- workType : `String`
- category : `String`

응답 예시
<pre>
{
  "status": 200,
  "message": "성공!",
  "data": {
    "recommend": "제로웨이스트 챌린지로는 다음 챌린지를 추천드려요!",
    "challenges": [
      {
        "title": "텀블러 사용 챌린지",
        "description": "일회용 컵이 아닌 텀블러 사용"
      },
      {
        "title": "플라스틱 줄이기",
        "description": "친환경 소재 제품 사용"
      },
      {
        "title": "장바구니 생활화",
        "description": "일회용 비닐봉투 지양"
      }
    ]
  }
}
</pre>

<br>

n | Note | Method | Endpoint | Role
-- | -- | -- | -- | --
4 | 자유 입력창 활성화 : <br> BE → AI | POST | /ai/chatbot/recommendation/free-text | 자연어 기반 챌린지 추천 

요청 예시
<pre>
application/json

{
  "memberId": 12345,
  "location": "도시",
  "workType": "사무직",
  "userMessage": "앉아서만 일하다 보니 대중교통타기 챌린지 하고 싶어요"
}
</pre>

설명 (전체 필수)
- memberId : `Integer`
- location : `String`
- workType : `String`
- userMessage : `String`

응답 예시
<pre>
{
  "status": 200,
  "message": "성공!",
  "data": {
    "recommend" :  "사용자님의 상황에 맞는 챌린지를 추천드려요!",
    "challenges": [
      {
        "title": "도보 출퇴근 챌린지",
        "description": "하루 30분 걷기"
      },
      {
        "title": "실내 스트레칭 챌린지",
        "description": "오전/오후 1회씩 스트레칭"
      },
      {
        "title": "자전거 출퇴근",
        "description": "주 3회 자전거 타기"
      }
    ]
  }
}
</pre>

<br>
<br>

## 3️⃣ 무분별한 챌린지 생성 검열 모델 API 설계

> 유사한 챌린지가 반복적으로 생성되어 서비스 품질이 저하되는 문제를 줄이고, <br /> 중복 없이 의미 있는 챌린지만 등록되도록 유도할 수 있습니다.

<img width="700" alt="image" src="https://github.com/user-attachments/assets/226664b6-bfa2-4c3e-98b8-acc466b793d3" />

n | Note | Method | Endpoint | Role
-- | -- | -- | -- | --
5 | 인증 여부 확인 요청 <br />: BE → AI | POST | /ai/challenges/group/validation | 챌린지 생성 요청 시, <br /> 제목 유사성과 기간 중복 여부를 기반으로 생성 가능성 판단 

요청 예시
<pre>
application/json

{
   "memberId" : 12345,
   "challengeName" : "비건 식단",      // 생성 예정인 챌린지 이름
   "startDate" : "2025-04-20",
   "endDate" : "2025-04-27"
   "challenge" : [
      { "id" : 200, "name" : "플로깅", "startDate" : "2025-01-01", "endDate" : "2025-06-30" },
      { "id" : 201, "name" : "비건 식단", "startDate" : "2025-01-01", "endDate" : "2025-06-30" }
      // (생략) 챌린지 이름, 시작날짜, 끝날짜 전체
      // 과거 챌린지에 대한 내용은 받지 않음 -> 현재 & 미래에 대해서만
   ]
}
</pre>

설명
- 필수 항목
     - memberId : `Integer`
     - challengeName : `String`
     - startDate : `Date`
     - endDate : `Date`
     - challenge : `List<>`
- 선택 항목 (challenge 안에 내용에 대해서)
     - id : `Integer`
     - name : `String`
     - startDate : `Date`
     - endDate: `Date`

응답 예시
<pre>
{
   "status": 200,
   "message": "챌린지 생성이 가능합니다.",
   "data": {
      "result" : true                   // Boolean > true : 생성 가능 , false : 생성 불가능
   }
}
</pre>

<br>
<br>

## 4️⃣ 사용자 참여 기반 주간 피드백 생성 모델

> 챌린지 참여 여부만으로는 파악하기 어려운 사용자의 실천 경험을 요약하여 <br /> 스스로의 주간 활동을 되돌아볼 수 있도록 유도합니다.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/6074f8f8-2148-4bee-b9ad-4fadff497599" />

n | Note | Method | Endpoint | Role
-- | -- | -- | -- | --
6 | 주간 피드백 생성 요청 <br />: BE → AI | POST | /ai/feedback | 사용자가 마이페이지에서 요청시, <br />  사용자 주간 데이터를 기반으로 피드백 생성

요청 예시
<pre>
application/json

{
  "memberId": 0,
  "personalChallenges": [
    {
      "id": 0,
      "title": "string",
      "isSuccess": true
    },
    {
      "id": 0,
      "title": "string",
      "isSuccess": false
    }
  ],
  "groupChallenges": [
    {
      "id": 0,
      "title": "string",
      "startDate": "2025-04-01T00:00:00",
      "endDate": "2025-04-30T23:59:59",
      "submissions": [
        {
          "isSuccess": true,
          "submittedAt": "2025-04-24T09:00:00"
        },
        {
          "isSuccess": false,
          "submittedAt": "2025-04-23T10:15:00"
        }
      ]
    },
    {
      "id": 1,
      "title": "string",
      "startDate": "2025-05-01T00:00:00",
      "endDate": "2025-05-31T23:59:59",
      "submissions": [
        {
          "isSuccess": true,
          "submittedAt": "2025-05-05T14:20:00"
        }
      ]
    }
  ]
}
// 개인 챌린지 전체와 참여하고 있는 단체 챌린지 전체에 대해서 받아야 할 것으로 예상됨
</pre>

설명
- 필수 항목
     - memberId : `Integer`
- 선택 항목 
     - personalChallenges : `List<>`
          - id : `Integer`
          - title : `String`
          - isSuccess : `Boolean`
     - groupChallenges : `List<>`
          - id : `Integer`
          - title : `String`
          - startDate : `Date`
          - endDate : `Date`
          - submissions : `List<>`
               - isSuccess : `Boolean` (true/false)
               - submittedAt : `Date`

응답 예시
<pre>
{
  "status": 200,
  "message": "주간 피드백이 성공적으로 생성되었습니다.",
  "data": {
    "memberId": 12345,
    "feedback": "이번 주에는 '텀블러 사용'과 '플로깅'을 실천하셨네요! 실천을 이어가는 모습이 멋져요 😊 다만, '멀티탭 코드 뽑기'와 '비건 식단'은 조금 아쉬웠어요. 다음 주엔 이 부분도 함께 도전해보면 어떨까요? 환경을 위한 꾸준한 실천, 정말 응원합니다 🌱"
  }
}
</pre>

<br>
<br>







