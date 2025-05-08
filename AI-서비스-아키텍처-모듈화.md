## 아키텍처

<img width="850" alt="Image" src="https://github.com/user-attachments/assets/eba8b664-0cac-4443-b76f-255a80397fc3" />



<br>

### 1-1. 각 모듈의 책임(Domain)과 기능

| 모듈 | 설명 | 분리 이유 |
|------|------|-----------|
| **Backend (BE)** | 모델 호출, 챌린지 등록/조회 처리 | 다양한 AI/DB 연계 및 확장성 확보 |
| **LLM ChatBot** | 챌린지 추천 (카테고리 기반/자유 입력 기반) | LLM 비용 최적화 및 챗봇 로직 분리 |
| **LLM Feedback** | 챌린지 참여 결과 피드백 생성               | 개인/단체 챌린지 성공/실패 이력을 기반으로 코멘트 생성 |
| **LLM Censorship**   | 챌린지 중복 여부 판단 및 필터링                 | 기존 챌린지와 유사 여부 비교 → 생성 가능 여부 판단 |
| **LLM Verify**   | 이미지 기반 인증 판단                         | 업로드된 인증 사진에 대해 성공/실패 여부 판독 |
| **Message Queue** | 이미지 인증 비동기 처리 | 안정적 분산 처리 및 확장성 확보 |
| **Database** | 사용자, 챌린지, 인증 결과 저장 | 영속성 및 조회 기능 담당 |
| **Output Guardrails** | 출력 포맷 및 유해성 검증                | 응답 JSON 포맷 확인, 필터링 및 Fallback 처리 |
| **Context Construction** | Query Rewriting + RAG Retrieval    | freetext 입력을 구조화하고 관련 문서 검색 후 포함 |
| **VectorDB** | 벡터 임베딩 기반 문서 저장소 | 유사 질문 대응, 대화 문맥 강화, <br />챗봇의 응답 정확도 향상을 위해 사용

### 1-2. Output Guardrails 분류

 - ChatBot_Output Guardrails : ChatBot 응답 검열 및 포맷 보정
 - FeedBack_Output Guardrails : FeedBack 응답 검열 및 포맷 보정
 - ChatBot 및 FeedBack 모델에서만 Output Guardrails를 적용한 이유
      - ChatBot과 Feedback 모델은 사용자의 입력에 대해 LLM의 자연어 응답을 그대로 사용자 UI에 출력하는 구조이기 때문
      - 응답의 품질 및 안정성을 확보하기 위해 Guardrails가 반드시 필요
      - 그 외 LLM 응답이 JSON으로 파싱되지 않거나, 필수 필드가 누락된 경우, 예외처리로 오류 감지 및 기본 응답으로 대체 필요
<br>

### 2. 모듈 간 인터페이스 설계 (API 명세 및 데이터 포맷)

| API 경로 | 호출 방향 | 설명 |
|----------|------------|------|
| `POST /ai/chatbot/recommendation/free-text` | Backend → LLM ChatBot (LangChain + Vector DB 경유) | 자연어 입력 기반 챌린지 추천 (RAG 사용) |
| `POST /ai/chatbot/recommendation/base-info` | Backend → LLM ChatBot | 정형화된 입력(카테고리 선택 등)에 따른 챌린지 추천 |
| `POST /ai/feedback` | Backend → LLM Feedback | 사용자의 후기나 평가에 대한 응답 생성 |
| `POST /ai/challenges/group/validation` | Backend → LLM Censorship | 단체 챌린지 조건에 대한 사전 검열 |
| `POST /ai/image/verification` | Backend → Message Queue → LLM Verify | 이미지 업로드 후 인증 요청 (S3 기반, 비동기 처리) |
| `POST /api/challenges/{challengeId}/image/verification/result` <br> (변경) `POST /api/verifications/{verificationId}/result` | LLM Verify → Backend | 이미지 인증 결과 콜백 전달 |

<br>

### 3. 모듈화로 기대되는 효과와 장점

#### 3.1. 효과 (구조적 이점)

| 효과 | 설명 |
|------|------|
| **도메인 책임 분리 (SRP)** | 기능별로 LLM을 나누어 역할을 명확히 함 → 코드/모델 간섭 최소화 |
| **독립 배포 가능성** | 각 LLM은 FastAPI 기반 자체 서버 → Docker 컨테이너 단위로 배포 가능 |
| **확장성 높은 구조** | 예: `챌린지 리포트`, `행동 기반 추천` 추가 시에도 기존 모듈 영향 없음 |
| **장애 격리** | 특정 LLM의 장애가 전체 시스템에 영향 주지 않음 → 안정성 확보 |

#### 3.2. 장점 (운영/비용적 이점)

| 장점 | 설명 |
|------|------|
| **출력 검증 효율화** | 사용자에게 직접 노출되는 응답에만 Output Guardrails 적용 → 비용/지연 최소 |
| **성능 튜닝 최적화** | 각 모델마다 prompt, 토큰 제한, 로딩 전략을 다르게 적용 가능 (메모리 및 latency 제어 유리) |
| **LLM 비용 최적화** | 챗봇에만 RAG (LangChain + ChromaDB) 구조 사용, 나머지는 경량 모델로 구성하여 비용 절감 |


<br>
 
### 4. 모듈화된 설계가 팀의 서비스 시나리오에 부합하는 이유

| 변화 시나리오 | 변경 대상 모듈 | 영향을 받는 범위 |
|--------------------------|----------------------|------------------------|
| 챌린지 추천 정책 변경 | `LLM ChatBot` | 챌린지 추천 관련 LLM 로직만 fine-tune또는 프롬프트 수정, 다른 모듈 영향 없음 |
| 피드백 문구 정책 변경 | `LLM FeedBack` |피드백 텍스트 생성 로직만 수정. DB구조나 챌린지 상태 로직은 그대로 유지가능 |
| 이미지 추론 모델 변경 | `LLM Verify` | 이미지 분석 모델만 교체 및 업그레이드 가능, 인증 데이터 처리 및 응답 포맷은 유지 |
| 챌린지 인증 기준 변경  | `LLM Censorship` | 챌린지 유사도 판단 기준만 수정, 챌린지 생성 로직은 변경 없이 사용 가능 |

- `ChatBot`은 사용자의 추천 요청에만 반응하고, `Feedback`, `Censorship`, `Verify`는 각기 독립적으로 동작
  > 챌린지 생성 정책이 변경되어도 `LLM Censorship`만 업데이트하면 되며, `ChatBot`, `Feedback`은 영향 없음

<br>