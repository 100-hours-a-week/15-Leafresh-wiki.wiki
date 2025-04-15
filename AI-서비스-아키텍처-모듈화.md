## 내용

![서비스 아키텍처 다이어그램 drawio](https://github.com/user-attachments/assets/b533d6d3-275b-40b2-b437-2abb5ab7d198)

<br>

### 1. 각 모듈의 책임(Domain)과 기능

| 모듈 | 설명 | 분리 이유 |
|------|------|-----------|
| **Client** | 사용자 요청의 시작점 (웹/앱) | UI와 로직 분리 |
| **Frontend** | 사용자 인터페이스 및 요청 전달 | 프론트 전용 유지보수 및 UX 대응 |
| **Application Service** | 요청 유효성 검사, API 경로 분기, 인증 등 | 모든 도메인 로직 중심 허브 |
| **Backend (BE)** | 모델 호출, 챌린지 등록/조회 처리 | 다양한 AI/DB 연계 및 확장성 확보 |
| **ChatBot LLM** | 챌린지 추천 (카테고리 기반/자유 입력 기반) | LLM 비용 최적화 및 챗봇 로직 분리 |
| **Censor LLM** | 챌린지 중복 여부 판단 및 필터링 | 정책 기반 검열 AI의 독립 운영 |
| **AI Model** | 이미지 인증 판별 모델 | GPU 서빙 분리 및 성능 확장성 |
| **Queue** | 이미지 인증 비동기 처리 | 안정적 분산 처리 및 확장성 확보 |
| **Database** | 사용자, 챌린지, 인증 결과 저장 | 영속성 및 조회 기능 담당 |

<br>

### 2. 모듈 간 인터페이스 설계 (API 명세 및 데이터 포맷)

| API 경로 | 호출 방향 | 요청 데이터 예시 | 응답 예시 |
|----------|-----------|------------------|------------|
| `POST /verify-image` | Backend → AI Model | `{ "file": img, "userId": 123, ... }` | `202 Accepted` (비동기 처리) |
| `POST /verify-result` | AI Model → Backend | `{ "userId": 123, "result": 1 }` | `200 OK` |
| `POST /chatbot/select-category` | Backend → ChatBot LLM | `{ "userId": 123, "category": "제로웨이스트" }` | 챌린지 추천 리스트 응답 |
| `POST /chatbot/freetext` | Backend → ChatBot LLM | `{ "message": "...", "context": ... }` | 자연어 기반 챌린지 추천 응답 |
| `POST /validate-challenge` | Backend → Censor LLM | `{ "title": "..." }` | `{ "valid": true }` |
| (Queue 처리) | Backend → Queue | 인증 요청 메시지 JSON | 비동기 처리 (ex. Celery, Redis 등) |
| (DB 저장) | Backend → Database | ORM 또는 SQL insert | 내부 트랜잭션 처리 (응답 없음) |

<br>

### 3. 모듈화로 기대되는 효과와 장점

- 도메인 별 역할 분리로 유지보수 용이
- 각 모델(AI/LLM) 독립 테스트 및 교체 가능
- 스케일 아웃 대응 가능 (AI Model / LLM만 확장)

<br>
 
### 4. 모듈화된 설계가 팀의 서비스 시나리오에 부합하는 이유


<br>