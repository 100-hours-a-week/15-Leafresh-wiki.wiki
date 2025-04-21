## 내용

<img width="800" alt="Image" src="https://github.com/user-attachments/assets/69125734-f70a-40cb-aade-522f396dd257" />

<br>

### 1. 각 모듈의 책임(Domain)과 기능

| 모듈 | 설명 | 분리 이유 |
|------|------|-----------|
| **Backend (BE)** | 모델 호출, 챌린지 등록/조회 처리 | 다양한 AI/DB 연계 및 확장성 확보 |
| **LLM ChatBot** | 챌린지 추천 (카테고리 기반/자유 입력 기반) | LLM 비용 최적화 및 챗봇 로직 분리 |
| **LLM Feedback** | 챌린지 참여 결과 피드백 생성               | 개인/단체 챌린지 성공/실패 이력을 기반으로 코멘트 생성 |
| **LLM Censor**   | 챌린지 중복 여부 판단 및 필터링                 | 기존 챌린지와 유사 여부 비교 → 생성 가능 여부 판단 |
| **LLM Verify**   | 이미지 기반 인증 판단                         | 업로드된 인증 사진에 대해 성공/실패 여부 판독 |
| **Message Queue** | 이미지 인증 비동기 처리 | 안정적 분산 처리 및 확장성 확보 |
| **Database** | 사용자, 챌린지, 인증 결과 저장 | 영속성 및 조회 기능 담당 |
| **Input Guardrails** | 입력값 검증 (비속어, 키워드 누락 등)      | 잘못된 요청 방지, Query Rewriting 전에 실행 |
| **Output Guardrails** | 출력 포맷 및 유해성 검증                | 응답 JSON 포맷 확인, 필터링 및 Fallback 처리 |
| **Context Construction** | Query Rewriting + RAG Retrieval    | freetext 입력을 구조화하고 관련 문서 검색 후 포함 |


### 1.1 Context Construction 블록 구분

1.  Context Construction A – freetext 전용

 - 위치: `/chatbot/freetext` 흐름 중간
 - 기능: 사용자 자연어 입력을 구조화한 후, 관련 문서를 RAG 방식으로 검색해 context에 포함
 - 기술: Query Rewriting + RAG Retrieval

2.  Context Construction B – 챌린지 검열 전용

 - 위치: `/validate-challenge` 요청 흐름 상단
 - 기능: 입력된 챌린지 정보(이름/기간 등)를 LLM이 잘 처리할 수 있도록 포맷 정규화
 - 기술: Query Rewriting Only (RAG 없음)

<br>

### 2. 모듈 간 인터페이스 설계 (API 명세 및 데이터 포맷)

| API 경로 | 호출 방향 | 요청 데이터 예시 | 응답 예시 |
|----------|-----------|------------------|------------|
| `POST /verify-image` | Backend → AI Model | `{ "file": img, "userId": 123, ... }` | `202 Accepted` (비동기 처리) |
| `POST /verify-result` | AI Model → Backend | `{ "userId": 123, "result": 1 }` | `200 OK` |
| `POST /chatbot/select-category` | Backend → ChatBot LLM | `{ "userId": 123, "category": "제로웨이스트" }` | 챌린지 추천 리스트 응답 |
| `POST /chatbot/freetext` | Backend → ChatBot LLM | `{ "message": "...", "context": ... }` | 자연어 기반 챌린지 추천 응답 |
| `POST /validate-challenge` | Backend → Censor LLM | `{ "title": "..." }` | `{ "valid": true }` |
| (Message Queue 처리) | Backend → Queue | 인증 요청 메시지 JSON | 비동기 처리 (ex. Celery, Redis 등) |
| (DB 저장) | Backend → Database | ORM 또는 SQL insert | 내부 트랜잭션 처리 (응답 없음) |

<br>

### 3. 모듈화로 기대되는 효과와 장점

- 도메인 책임 분리 (SRP) : 기능별 LLM을 분리함으로써 개발, 테스트, 배포 범위 최소화
-  확장성 높은 구조 : 새로운 기능 추가 시 다른 모듈에 영향 없이 병렬 확장 가능
- 에러 영향 최소화 : 한 모듈의 장애가 전체 시스템에 전파되지 않음
- 성능 튜닝 최적화 : 모델별 Prompt/토큰/메모리 튜닝이 개별화 가능

<br>
 
### 4. 모듈화된 설계가 팀의 서비스 시나리오에 부합하는 이유

| 변화 시나리오 | 변경 대상 모듈 | 영향을 받는 범위 |
|--------------------------|----------------------|------------------------|
| 챌린지 추천 정책 변경 | `ChatBot LLM` | LLM만 fine-tune, 다른 모듈 영향 없음 |
| 챌린지 생성 시 검열 기준 변경 | `Censor LLM` | 검열 LLM만 교체, Backend/DB 영향 없음 |
| 이미지 추론 모델 업그레이드 | `AI Model` | 모델만 교체 가능, 인증 로직 전체 유지 |
| 프론트 UI 리뉴얼 | `Client / Frontend` | 백엔드/API 구조 변경 불필요 |
| DB 스키마 변경 | `Database`, `Backend` | 프론트/LLM/모델 영향 없음 |

- `ChatBot`은 사용자의 추천 요청에만 반응하고, `Feedback`, `Censor`, `Verify`는 각기 독립적으로 동작
- 예시: 챌린지 생성 정책이 변경되어도 `LLM Censor`만 업데이트하면 되며, `ChatBot`, `Feedback`은 영향 없음
- 자유 입력(`/freetext`)이 다양한 의도로 분기되어도, 단일 Router가 아닌 **정적 API 분기로 처리되기 때문에 확장과 테스트가 용이**

<br>