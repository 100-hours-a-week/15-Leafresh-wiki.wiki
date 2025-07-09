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

- 정확도 `75.71% -> 98.68%`로 23%p 이상 향상, 특히 오탐율 0.0% 달성 -> 챌린지 문맥에 맞는 이미지 판단의 안정성 확보

- 프롬프트 정교화(LangChain PromptTemplate 도입) 및 초고해상도 이미지 리사이징 적용 -> LLM 입력의 일관성 확보 + 챌린지 의미 기반 판단 정확도 향상

- 총 76개의 테스트 케이스 중 75개 정상 판별, 과탐율도 `1.32%`로 대폭 개선 -> 기존의 흐릿한 이미지, 불명확한 문구 등의 이슈 대부분 해결 


### 4-2. 챌린지 생성 검열 모델 (Censorship Model)

<img width="550" alt="스크린샷 2025-07-09 오전 10 01 08" src="https://github.com/user-attachments/assets/2c5fe48e-a33b-4ab5-ab87-0bf183ec6aaa" />

- MVP Release vs. MVP Refactoring (VertexAI)
    - Prompt Tuning & Rule-Based Filter (5개) 도입
    - 정확도 : `66.0% -> 96.0%`로 30%p 향상

- V2 Release vs. V2 Refactoring (HyperCLOVAX-1.5B)
    - Prompt 질문 형태 변경 및 이분화 & Rule-Based Filter 추가
    - 정확도 : `66.0% -> 87.27%`로 약 21.3%p 향상
    - 과탐율 : 34.0% -> 5.45%로 대폭 감소

- `동일 조건의 테스트에서 HyperCLOVAX-1.5B 자체 모델이 87.27%의 정확도 달성, VertexAI의 90.91%와 유사한 성능 확보!`

<br>

## 5. Multiprocessing

구조 | 요청 수 | 세마포어 | 프로세스 수 | 평균 응답 시간 | 총 소요 시간 | 비고
-- | -- | -- | -- | -- | -- | --
단일 프로세스 | 1000 | 50 | 1 | 83.80초 | 1717.64초 | 병목 심함
단일 프로세스 | 1000 | 4 | 1 | 7.48초 | 1873.65초 | 처리 시간 증가
단일 프로세스 | 1000 | 2 | 1 | 3.55초 | 1777.55초 | 평균 응답 개선
멀티 프로세스 | 1000 | - | 4 | OOM | - | 메모리 초과
멀티 프로세스 | 1000 | - | 2 | `2.39초` | `1196.16초` | ✅ 최적 구조

- 단일 프로세스 구조는 세마포어 조정으로 응답 속도는 개선됐지만, 총 처리 시간은 크게 줄지 않음

- 멀티 프로세스 4개는 메모리 부족으로 실행 불가

- 멀티 프로세스 2개는 응답 시간과 총 소요 시간 모두 가장 우수

- `따라서 프로세스 2개로 나누어서 병렬 처리하는 구조가 가장 안정적이고 효율적이라고 생각`

<br>



