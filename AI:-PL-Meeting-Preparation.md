## 1. MVP Bigbang AI Architecture

<img width="1000" alt="MVP_Bigbang_AI아키텍처" src="https://github.com/user-attachments/assets/fb6837d8-5ab1-4531-90e1-27e5d3bfa215" />

- 모델 3개 존재

    - 챌린지 이미지 인증 모델 | Verify Model | VertexAI (Gemini-2.0-flash)
        - 비동기 API로 통신 + 모델 자체적으로 Task Queue(Cloud Pub/Sub)를 사용하여 메시지 관리
        - 사용자의 사진은 전달받은 URL을 통해서 GCS에 접근 -> 해당 사진 다운로드 받아서 처리 
        - Pub/Sub을 사용하면서 Worker가 상시 돌아가야했는데, 파이썬의 멀티 스레딩을 사용하여 백그라운드 처리

    - 챌린지 생성 검열 모델 | Censorship Model | VertexAI (Gemini-2.0-flash)
        - 동기 API로 통신
        - 단순히 모든 유사도는 prompt를 통해 VertexAI가 걸러내는 방식

    - 챗봇 모델 | Chatbot Model | VertexAI (Gemini-2.0-flash)
        - 카테코리 기반으로 3개 추천해주는 API와 자유 채팅으로 3개 추천해주는 API 구현 
        - LangChain과 RAG를 활용하여 친환경과 관련된 내용 추천 

- (피드백 모델은 나중에 추가)
<br>

## 2. V2 CI/CD AI Architecture

<img width="1000" alt="V2_CI:CD_AI아키텍처" src="https://github.com/user-attachments/assets/27257832-e8c2-4606-b813-c3a7a631fa8e" />

- 자체모델로 바뀌면서 GPU 서버 2개로 나누어서 운영 

- 모델 4개 존재

    - 챌린지 이미지 인증 모델 | Verify Model | LLaVA-13B -> VertexAI (Gemini-2.0-flash)
        - BE->AI : API -> Cloud Pub/Sub 통신으로 변경 (AI : Subscribe)
        - 이벤트 챌린지와 개인 챌린지는 LangChain의 PromptTemplate을 사용하여 미리 저장 -> 요청이 들어오면 key값을 통해 prompt을 찾아서 모델에 삽입
        - 단체 챌린지에서 인증 요청이 들어올 경우 MongoDB에 해당 챌린지에 대한 Prompt가 있는지 확인 
            - 있을 경우 : 해당 prompt를 가져와서 모델에 삽입
            - 없을 경우 : VertexAI를 통해서 인증에 필요한 프롬프트를 만듦 -> MongoDB에 저장하고, 모델에 삽입

    - 챌린지 생성 검열 모델 | Censorship Model | Mistral-7B -> HyperCLOVAX-1.5B
        - HyperCLOVAX 모델로 변경하면서, 프롬프트를 2단계로 변경하여 진행
        - 진행 과정
            - Rule-Based Filtering : 사전에 11개 항목 정의
            - 1차 prompt : 친환경 주제 적합성 판단
            - Date Filtering : 동일 기간의 기존 챌린지 확인
            - 2차 prompt : 유사 챌린지 존재 여부 판단 

    - 챗봇 모델 | Chatbot Model | Mistral-7B
        - SSE 도입
        - 모델 경량화 : 4bit

    - 피드백 모델 | Feedback Model | Mistral-7B
        - FastAPI의 비동기 API로 통신 
        - 모델 경량화 : 4bit

<br>

## 3. V3 Kubernetes AI Architecture

<img width="1000" alt="V3_Kubernetes_AI아키텍처" src="https://github.com/user-attachments/assets/bac96f78-c8ef-45c3-b6d8-00f36aea181c" />

- LLaVA-13B 모델의 서빙 불가능함으로 인해서 GPU 서버 2개에서 'CPU 서버 하나, GPU 서버 하나'로 변경 

- 모델 4개 존재
    - 챌린지 이미지 인증 모델 | Verify Model | VertexAI (Gemini-2.0-flash)
        - AI->BE : API -> Cloud Pub/Sub (AI : Publisher)
        - Retry 로직을 위해 DLQ 사용 

    - 챌린지 생성 검열 모델 | Censorship Model | HyperCLOVAX-1.5B
        - 멀티 프로세싱 적용 : 동시에 2개 병렬 처리 가능 

    - 챗봇 모델 | Chatbot Model | Mistral-7B
        - vllm 도입 

    - 피드백 모델 | Feedback Model | Mistral-7B
        - vllm 도입
        - 모델 자체적으로 Task Queue(Redis Pub/Sub)를 사용하여 메시지 관리 
        - AI <-> BE : 쌍방 통신을 API에서 Cloud Pub/Sub으로 변경 
        - Retry 로직을 위해 DLQ 사용 

<br>

## 4. Unit Test Result

### 4-1. 챌린지 이미지 인증 모델 (Verify Model)

<img width="550" alt="스크린샷 2025-07-09 오전 9 59 25" src="https://github.com/user-attachments/assets/5d6a5a91-8e9b-4c1d-83a7-35e9f38b5e95" />

### 4-2. 챌린지 생성 검열 모델 (Censorship Model)

<img width="550" alt="스크린샷 2025-07-09 오전 10 01 08" src="https://github.com/user-attachments/assets/2c5fe48e-a33b-4ab5-ab87-0bf183ec6aaa" />

- (테스트 결과 2개 삽입 및 간단 설명)

<br>

## 5. Multiprocessing

- (간단 설명)

<br>



