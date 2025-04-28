# **배경 (Background)**

- **프로젝트 목표 (Objective):**
    
    사용자에게 개인화된 환경 단체 챌린지를 추천하고, 그 결과를 통해 **참여 유도뿐 아니라 새로운 챌린지 생성까지 연결**하여 플랫폼 내 활동성을 증대시킨다.
    
    - **Key Result 1:** 챗봇을 통한 단체 챌린지 추천 클릭률 15% 이상
    - **Key Result 2:** 챗봇 추천 챌린지를 통한 참여 완료율 20% 이상
    - **Key Result 3:** 챗봇 추천 결과로 생성된 신규 챌린지 비율 10% 이상
- **문제 정의 (Problem):**
    - 환경 챌린지 선택에 어려움을 겪는 사용자들이 많음 (선택 피로도)
    - 주제와 무관한 대화로 챗봇 흐름이 이탈할 수 있음
    - 사용자의 아이디어나 필요가 기존 챌린지에 부합하지 않는 경우, 자연스러운 생성 경로가 부족함
- **가설 (Hypothesis):**
    - 사용자 생활 형태(거주지/근무형태 등)를 기반으로 챌린지를 추천하면 사용자 경험과 추천 성공률이 증가할 것이다.
    - 챗봇을 환경 대화 중심으로 제한함으로써 유입 목적과 일관성을 유지할 수 있다.
    - 챗봇이 제공하는 챌린지 추천 결과가 단순 소비에 그치지 않고, **사용자가 직접 챌린지를 생성하는 흐름으로 자연스럽게 연결된다면** 플랫폼 내 유의미한 콘텐츠가 확장될 수 있다.

# **목표가 아닌 것 (Non-goals) (Optional)**

- 개인 챌린지 생성 기능
- 챗봇 내 참여 완료 처리 (챌린지 신청 및 생성은 별도 API에서 진행)

# **설계 및 기술 자료 (Architecture and Technical Documentation)**

## API 명세

### 사용자 기본 정보 키워드 선택

- **API 명세**
    - `POST /api/chatbot/recommendation/base-info`
- **권한**
    - 로그인한 사용자 (`IsAuthenticatedUser`)
- **요청 (Request Body)**

```json
{
  "location": "string",
  "workType": "string",
  "category": "string"
}
```

- **처리 로직**
    1. 요청 본문 필드에 대해 유효성 검사 수행
        - location, workType, category가 null이거나 빈 문자열이면 400 Bad Request 반환
        - category가 유효한 사전 정의된 카테고리 목록에 없는 경우에도 예외 처리 필요
    2. 인증된 사용자 정보 획득 (`memberId`)
    3. AI 서버 내부 호출
        - 경로: `/ai/chatbot/recommendation/base-info`
        - 요청 body: `{ memberId, location, workType, category }`
        - 응답: 추천 문장 + 챌린지 리스트
    4. AI 서버 응답 데이터를 사용자 응답 포맷으로 가공하여 반환
        - 추천 메시지(`recommend`)
        - 추천 챌린지 리스트 (`challenges`: title, description)
    5. 추천된 챌린지를 사용자가 직접 선택해 참여하거나, 추천 결과를 기반으로 **새로운 단체 챌린지를 생성**할 수 있는 연결 흐름 제공 예정
- **트랜잭션 관리:**
    - 트랜잭션은 불필요 (단순 조회 + 외부 호출)
    - 단, 실패 시 로깅 필요 (예: `AI 응답 없음`, `응답 파싱 실패` 등)
- **추가 고려 사항:**
    - 추후 챌린지 생성 흐름으로 연결 시, 해당 추천 결과를 바탕으로 기본값을 포함한 챌린지 생성 폼 pre-fill 로직 설계 필요
    - AI 응답 캐싱은 고려하지 않음 (입력 조합이 다양하고 응답이 동기적임)

### 자유 채팅 입력

- **API 명세**
    - `POST /api/chatbot/recommendation/free-text`
- **권한**
    - 로그인한 사용자 (`IsAuthenticatedUser`)
- **요청 (Request Body)**

```json
{
  "message": "string"
}
```

- **처리 로직**
    1. 요청 본문 필드에 대해 유효성 검사 수행
        - `message`가 null이거나 빈 문자열이면 `400 Bad Request` 반환
        - `message`가 문자열이 아닌 타입이거나, 최소 길이 조건(예: 5자 이상)을 만족하지 않으면 `422 Unprocessable Entity` 반환
    2. 인증된 사용자 정보 획득 (`memberId`)
    3. ~~사용자 환경 정보 (예: location, workType)는 세션이나 DB를 통해 조회~~
        - ~~또는 프론트엔드에서 이전 선택값을 함께 보내도록 설계 가능~~
        - AI 서버에서 관리
    4. AI 서버 내부 호출
        - 경로: `/ai/chatbot/recommendation/free-text`
        - 요청 body: `{ memberId, location, workType, message }`
        - 응답: 추천 문장 + 챌린지 리스트
    5. AI 응답을 사용자 응답 포맷으로 가공하여 반환
        - 추천 메시지(`recommend`)
        - 추천 챌린지 리스트 (`challenges`: title, description)
    6. 추천된 챌린지는 기존 챌린지로 참여할 수도 있고, 해당 내용을 기반으로 **새로운 단체 챌린지 생성** 흐름으로 이어질 수 있음
- **트랜잭션 관리**
    - 트랜잭션 필요 없음 (단순 조회 + 외부 호출)
    - 단, AI 응답 실패 시 `로그 기록` 및 사용자에게 fallback 메시지 제공 필요
- **추가 고려 사항**
    - 프론트엔드에서 자유 채팅 전 `기본 정보 수집` API 호출을 마친 사용자만 접근 가능하도록 제한
    - 추천된 챌린지를 새로 생성하는 기능은 `챌린지 생성 API`와 연결되어야 하며, 이때 기존 추천 데이터를 `pre-fill` 값으로 활용 가능
    - 환경 주제가 아닌 내용일 경우, AI 서버에서 자동 필터링 후 환경 관련 주제로 다시 유도하는 응답을 반환해야 하며, 이 흐름에 맞춰 UX 대응 필요
    - ~~자유 채팅 요청의 응답 속도 SLA는 최대 1초 내 도달을 목표로 함 (동기 처리이기 때문)~~ AI 모델 성능에 따라 달라질 듯함

## **사용 기술 (Optional)**

- **Backend:** Java / Spring Boot 3.4.5
- **AI Server:** Python FastAPI + OpenAI 기반 자연어 처리
- **Infrastructure:** AWS (EC2, S3, RDS, ElastiCache)
- **통신 방식:** HTTP (동기 방식, ~~평균 응답 시간 < 1초~~)

# **이외 고려사항들 (Other Considerations) (Optional)**

- **속도 측면:**
    - 챗봇 응답 지연 시 사용자 이탈 가능 → 평균 1초 이내 응답 유지
- **UX 제한:**
    - 환경 주제 외 대화는 `"저는 친환경 챌린지를 추천해드리는 Leafresh 챗봇이에요! 환경 관련 질문을 해주시면 더  잘 도와드릴 수 있어요."` 응답하도록 설계
- **검열/보안:**
    - AI 입력 값에 대해 금칙어, 부적절 키워드 필터링 검토 필요
- **유효성 검사:**
    - BE에서 최소 길이/비어있는 값 체크 로직 필수

# **함께 논의하고 싶은 내용 (Open Questions) (Optional)**

- 챗봇 응답 실패 시 UX 전략: 프론트에서 기본 추천 챌린지를 보여줄지 여부?
- ~~챗봇 추천 결과 저장 여부 (향후 분석용 로그 저장 고려?)~~ 안 하기로 함
- 메시지 필터링 기준 및 키워드 범위 수립 필요

# **용어 정의 (Glossary) (Optional)**