# 📋 주간 보고 : Sprint3

<br>

## 1. Sprint 3 현재 진행 상황 보고

- 기간 : 2025.04.29(화) ~ 2025.05.07(수) [약 9일간 진행]
- 진행 내용 요약
     - 전체 서비스 MVP 기능 구현을 목표로 진행되었으며, 현재까지 약 60% 수준의 구현 완료
     - 전체 시스템 연동과 테스트 진행중 

- 파트별 진행 내용 요약

     stack | overall goal | completed
     -- | -- | --
     FE | - 프로젝트 세팅 <br> - 로그인, 회원가입 <br> - 공통 기능 개발 (컴포넌트, 커스텀 훅, 래퍼) <br> - 챌린지 서비스 구현 <br> - 챗봇 구현 | - 로그인, 회원가입 기능 구현 <br> - 공통 기능 개발 (컴포넌트, 커스텀 훅, 래퍼) 개발 완료 <br> - 일부 페이지 제작 
     BE | Auth, Member, Challenge, Chatbot 도메인 개발 예정 <br> - 4/28 - 4/29 : 프로젝트 셋팅 (프로젝트 생성 및 깃허브 연결) <br> - 4/30 - 5/2 : OAuth + JWT 하이브리드 구현 <br> - 5/2 - 5/4 : 개인 챌린지 구현 <br> - 5/5 - 5/7 : 단체 챌린지 구현 <br> - 5/8 - 5/9 : 챗봇 구현 <br> - 5/10 - 5/11 : 점검 및 누락 부분 구현 | >> 전체 기능 구현 완료 <br><br> - 로그인, 회원가입, 개인 챌린지, 단체 챌린지, 챗봇 기능 구현 완료 <br> - FE, AI와 통신 테스트 진행 완료
     AI | [LLM chatbot Model] <br> - Vertex AI 기반 gemini-1.5-flash API 모델 연결 <br> - Qdrant 벡터DB 서버 연결 <br> - LLM 호출 및 핸들러 함수 개발 <br> - FastAPI 서버 구현 및 연결 <br> - LLM + RAG 기반으로 자유 텍스트 입력 대응 <br> - 예외처리 설정 <br> - Qdrant 벡터DB를 활용한 문서 검색 <br> - LangChain으로 RAG 체인 구성 <br><br> [LLM verify Model] <br> - Vertex AI 기반 gemini-1.5-pro API 모델 연결 <br> - MQ (Cloud Pub/Sub) 연결 <br> - GCS 연결 <br> - FastAPI 서버 구현 및 연결 <br><br> [LLM Censorship Model] <br> - Vertex AI 기반 gemini-1.5-flash API 모델 연결 <br> - DB 정보를 기반으로 프롬프팅 진행 <br> - FastAPI 서버 구현 및 연결 | >> 전체 기능 구현 완료 <br><br> - 챌린지 이미지 인증 모델 구현 완료 <br> - 무분별한 챌린지 생성 검열 모델 구현 완료 <br> - 사용자 맞춤형 챌린지 추천 챗봇 구현 완료 <br> - BE와 통신 테스트 진행 완료
     CL | - 빅뱅 배포용 인프라 구성 <br> - Discord 연동 <br> - 수동 배포 및 롤백 전략 스크립트화 <br> - sftp 실제 적용 <br> - GCP 모니터링 및 로깅 확인 <br> - 헬스 체크 <br> - Nginx 적용 | - 빅뱅 배포용 인프라 구성 <br> - sftp 실제 적용 <br> - GCP 모니터링 및 로깅 확인  

<br>
<br>

## 2. Sprint 3-2주차 목표 

- 전체 목표
     - MVP 기능 완성 및 5월 12일 v1 배포
     - 로그인, 개인 챌린지, 단체 챌린지, 챗봇 기능 개발 진행
     - 핵심 사용자 기능을 구현하여, 서비스의 기본적인 구조를 완성하는 것

- 파트별 목표 및 미완료 이슈

     stack | week's goal | not completed
     -- | -- | --
     FE | - 추가 공통 기능 개발 <br> - 챌린지 기능 구현 <br> - 챗봇 구현 | 전체 페이지 제작중 
     BE | - 단체 챌린지 구현 <br> - 챗봇 구현 <br> - 누락 및 오류 점검 | None
     AI | [LLM chatbot Model] <br> - Free-text RAG 응답 이중 직렬화 문제 해결 <br> - 더미 문서 생성 개선 <br> - FastAPI 예외 처리 정비 <br><br> [LLM verify Model] <br> - pub/sub의 worker.py 파일을 main.py 실행할 때 같이 실행되도록 변경 <br> - router.py로 나누어서 관리 <br> - API 응답 형식 변경 <br> - FastAPI 예외 처리 추가 <br><br> [LLM Censorship Model] <br> - 모델 구현 및 FastAPI 연결 <br> - router.py 파일로 나누어 관리 <br> - 예외 처리 코드 추가 | None
     CL | - 헬스 체크 <br> - Nginx 적용 <br> - Discord 연동 <br> - 수동 배포 및 롤백 전략 스크립트화 | - Nginx 적용 <br> - Discord 연동 

     - [+] 지속적인 테스트를 통해서 누락 및 오류 재점검 예정
     - [+] 트러블슈팅 내용 작성
<br>
<br>

## 3. 논의가 필요한 이슈

### 3.1. AI 부분
- 전체 연결 후 : AI -> BE 비동기 전송 방식 테스트 진행 
- chatbot 모델에서 Free-text RAG 응답 이중 직렬화 문제
     - "challenges"가 문자열(str)로 파싱되는 경우 json.loads()로 재파싱 로직 유지
     - GPT 응답이 구조적 JSON으로 오지 않는 경우 re.search로 JSON 블록만 추출해 사용
- chatbot 모델에서 더미 문서 생성 개선
     - 챌린지 문서 생성기 generate_challenge_docs.py 개선
- FastAPI 예외 처리 추가/정비
     - raise HTTPException(...) 발생 시, 이후 except Exception에서 이를 다시 잡아 502로 오버라이딩되는 문제 해결
     - except HTTPException as http_err: 블록을 통해 먼저 예외 잡아 그대로 raise

### 3.2. CL 부분 
- Nginx와 Discord 연동 (오늘 진행 예정)


<br>
<br>

## 4. [추가] 화면 구성

### 4.1. 챗봇 구성
<div style="display: flex;">
  <img src="https://github.com/user-attachments/assets/f23155cf-9897-4519-be90-dc99ba00b138" width="300" />
  <img src="https://github.com/user-attachments/assets/c53f6c79-a801-4ca1-814d-cca3113e0547" width="300" />
</div>

### 4.2. 챌린지 상세
<div style="display: flex;">
  <img src="https://github.com/user-attachments/assets/4c2e6c88-8f05-4dfa-94e1-8866a3f23de2" width="300" />
  <img src="https://github.com/user-attachments/assets/685ed4b8-1f69-4fe2-8fd4-e82aecad5e70" width="300" />
</div>

### 4.3. 챌린지 인증
<div style="display: flex;">
  <img src="https://github.com/user-attachments/assets/615510ba-daba-485d-b2d5-d5b935df106b" width="300" />
  <img src="https://github.com/user-attachments/assets/9e77f7ad-9311-4bad-a31b-a5127c4f1bd3" width="300" />
<div>

<br>
<br>


