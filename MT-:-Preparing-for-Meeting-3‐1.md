# 📋 주간 보고 : Sprint2 -> Sprint3

<br>

## 1. 지난주 진행 상황 보고 (Sprint 2)

- 기간 : 2025.04.22(화) ~ 2025.04.28(월)
- 진행 내용 요약
     - 서비스 기능 구현을 위한 기술 검토 및 시스템 아키텍처 설계 진행 
- 주요 결과물

  stack | result | note
  -- | -- | --
  FE | 3,4 단계 진행 및 제출 완료 <br> (과제를 진행하면서 필요한 기술에 대한 문서화 및 정리) | 컴포넌트 설계 : [피그마](https://www.figma.com/design/ATygL6DIqhiBzlJUnSfX5g/Leafresh-%ED%94%BC%EA%B7%B8%EB%A7%88?node-id=7223-21707&p=f&t=zWLjPC5YMd2jupqH-0) <br> Tanstack Query 캐싱키 관리 및 Invalidate 시점 : [구글 시트](https://docs.google.com/spreadsheets/d/1hZuQWg8OAr7PXvL7S9z5Z_kMoJLsG0tE3VFgjE_OoXw/edit?gid=0#gid=0) <br> 롱폴링 데이터 통신 방법 정리 : [노션](https://aboard-teeth-ea5.notion.site/SSE-1dca0c19894d80329902ea131284c4f7)
  BE | 2,3,4 단계 진행 및 제출 완료 <br>  - 3단계 : 기술 검토 및 선정 wiki 작성 및 제출 완료 <br> - 4단계 : 프로젝트 도메인 테크 스펙 작성 및 제출 완료 | [3단계 보고서 페이지 이동](https://github.com/100-hours-a-week/15-Leafresh-wiki/wiki/Backend:-%EA%B8%B0%EC%88%A0-%EA%B2%80%ED%86%A0-%EB%B0%8F-%EC%84%A0%EC%A0%95) <br> [4단계 보고서 페이지 이동](https://github.com/100-hours-a-week/15-Leafresh-wiki/wiki/Backend:-Domain-Tech-Spec)
  AI | 4,5,6,7 단계 진행 및 제출 완료 <br> - 4단계 : LangChain 기반 멀티스텝 AI 구현 검토 <br> - 5단계 : RAG 적용 <br> - 6단계 : MCP 활용 설계 <br> - 7단계 : 서비스 인프라 확장성과 모니터링 설계 | - LangChain, RAG 사용 <br> - MCP 사용 X <br> - [AI 아키텍처 링크](https://github.com/100-hours-a-week/15-Leafresh-wiki/wiki/AI-%EC%84%9C%EB%B9%84%EC%8A%A4-%EC%9D%B8%ED%94%84%EB%9D%BC-%ED%99%95%EC%9E%A5%EC%84%B1%EA%B3%BC-%EB%AA%A8%EB%8B%88%ED%84%B0%EB%A7%81-%EC%84%A4%EA%B3%84)  
  CL | 4,5(,6) 단계 진행 및 제출 완료 <br> - 4단계 : 컨테이너 기반 아키텍처 설계 <br> - 5단계 : Kubeadm 기반 아키텍처 설계 <br> - 6단계 : Kubernetes (EKS) 기반 아키텍처 설계 | [4단계 보고서 페이지 이동](https://github.com/100-hours-a-week/15-Leafresh-wiki/wiki/Cloud-Wiki-4%EB%8B%A8%EA%B3%84:-Docker-%EC%BB%A8%ED%85%8C%EC%9D%B4%EB%84%88%ED%99%94-%EB%B0%B0%ED%8F%AC) <br> [5단계 보고서 페이지 이동](https://github.com/100-hours-a-week/15-Leafresh-wiki/wiki/Cloud-Wiki-5%EB%8B%A8%EA%B3%84:-Kubeadm-%EC%98%A4%EC%BC%80%EC%8A%A4%ED%8A%B8%EB%A0%88%EC%9D%B4%EC%85%98)

<br>
<br>

## 2. 완료되지 않은 이슈 (Sprint 2)

stack | issue | note
-- | -- | --
FE | - | -
BE | - | -
AI | 8단계 : AI 최종 통합 설계 및 회고 | 개발과 동시에 진행하며 오늘 안에 작성 예정
CL | 6단계 : Kubernetes 기반 아키텍처 설계 및 문서화 | 오늘 안에 보고서 작성 예정 
 
<br>
<br>

## 3. Sprint 3 목표

- 기간 : 2025.04.28(월) ~ 2025.05.11(일) [2주간 진행]
- 목표
     - MVP 기능 완성 및 5월 12일 v1 배포
     - 로그인, 개인 챌린지, 단체 챌린지, 챗봇 기능 개발 진행
     - 핵심 사용자 흐름을 구현하여, 서비스의 기본적인 구조를 완성하는 것

<br>
<br>

## 4. Sprint 3 일정 

| stack | goal | week's goal |
|------|-------------|------|
| FE | 1순위 작업 : 프로젝트 세팅 <br> - 폴더 구조 <br> - 라우팅 경로 <br> - Linting <br> - 라이브러리 설치 <br> - devDependencies 설치 <br><br> 2순위 작업 : 공용 기능 및 컴포넌트 개발 <br> - 커스텀 fetch <br> - 인증 인가 <br> - 공용 컴포넌트, Wrapper 개발 <br> - 커스텀 훅 개발 <br><br> 3순위 작업 : 각 페이지 분할 개발 | [Sprint 3-1주차] <br> - 프로젝트 세팅 <br> - 로그인, 회원가입 <br> - 공통 기능 개발 (컴포넌트, 커스텀 훅, 래퍼) <br><br> [Sprint 3-2주차] <br> - 추가 공통 기능 개발 <br> - 챌린지 서비스 구현 <br> - 챗봇 구현 |
| BE | Auth, Member, Challenge, Chatbot 도메인 개발 예정 <br> - 4/28 - 4/29 : 프로젝트 셋팅 (프로젝트 생성 및 깃허브 연결) <br> - 4/30 - 5/2 : OAuth + JWT 하이브리드 구현 <br> - 5/2 - 5/4 : 개인 챌린지 구현 <br> - 5/5 - 5/7 : 단체 챌린지 구현 <br> - 5/8 - 5/9 : 챗봇 구현 <br> - 5/10 - 5/11 : 점검 및 누락 부분 구현 | [Sprint 3-1주차] <br> - 개발 환경 세팅 <br> - 로그인 구현 <br> - 개인 챌린지 구현 <br><br> [Sprint 3-2주차] <br> - 단체 챌린지 구현 <br> - 챗봇 구현 <br> - 누락 및 오류 점검 |
| AI | [LLM chatbot Model] <br> - Vertex AI 기반 gemini-1.5-flash API 모델 연결 <br> - Qdrant 벡터DB 서버 연결 <br> - LLM 호출 및 핸들러 함수 개발 <br> - FastAPI 서버 구현 및 연결 <br> - LLM + RAG 기반으로 자유 텍스트 입력 대응 <br> - 예외처리 설정 <br> - Qdrant 벡터DB를 활용한 문서 검색 <br> - LangChain으로 RAG 체인 구성 <br><br> [LLM verify Model] <br> - Vertex AI 기반 gemini-1.5-pro API 모델 연결 <br> - MQ (Cloud Pub/Sub) 연결 <br> - S3 연결 <br> - LangChain : PromptTemplate & MultiPromptChain <br> - FastAPI 서버 구현 및 연결 <br><br> [LLM Censorship Model] <br> - Vertex AI 기반 gemini-1.5-flash API 모델 연결 <br> - DB 정보를 기반으로 프롬프팅 진행 <br> - FastAPI 서버 구현 및 연결 | [Sprint 3-1주차] <br> - 개발 환경 세팅 <br> - 챗봇 모델 구현 <br> - 챌린지 이미지 인증 모델 구현 <br><br> [Sprint 3-2주차] <br> - 챌린지 생성 모델 구현 <br> - FastAPI 구현 및 연결 <br> - 응답 성능 고도화 진행 |
| CL | 1순위 작업 (약 6-7일 소요 예정) <br> - 인프라 비용 산정 <br> - 개발 인프라 구축 및 초기 세팅 <br> - 스토리지 및 도메인 연동 <br> - CI/CD 파이프라인 및 배포 자동화 구축 <br> - 서비스 구동 및 통합 테스트 준비 <br> - Health Check 기반 아키텍처 작동 유무 확인 <br> - Discord 알람 구축 <br><br> 2순위 작업 (약 2.5-3일 소요 예정) <br> - 통합 테스트 및 장애 대응 시나리오 구축 <br> - 비상 배포/롤백 방법 정리 <br> - 모니터링 및 로그 수집 초기 세팅 <br><br> 3순위 작업 (약 1-1.5일 소요 예정) <br> - 인프라 비용 대략 모니터링 <br> - 아키텍처 문서화 및 스프린트 회고 | [Sprint 3-1주차] <br> - 1순위 작업 완료 목표 <br><br> [Sprint 3-2주차] <br> - 2순위 작업 완료 목표 <br><br> (3순위 작업은 병렬적으로 진행하거나, 스프린트 막바지에 시간이 남을 때 수행 예정) |
<br>
<br>

## 5. 논의가 필요한 이슈

- MQ (Message Queue) 관련 토론 예정

     - Cloud Pub/Sub을 사용한 방법 (현재 채택한 방법) -> 나중에 AWS에서 SQS를 사용할 예정
          - 초기 구현 간편 : 인프라 설정 없이 바로 사용 가능 + 별도 브로커 설치 없이 개발 및 테스트할 수 있음
          - 확장성 : 메시지 수가 증가하면 자동으로 확장함 + 서버 관리/운영 비용이 사실상 없음 (메시지 서버 직접 관리 안함)
          - 재시도 및 내구성 지원 : 메시지 전송 실패 시 재시도 메커니즘을 제공함 + 작업 실패나 오류 상황에서도 메시지 손실의 위험이 매우 낮음
     - Python의 Celery + Redis(RabbitMQ)를 사용하는 방법

          <img width="800" alt="image" src="https://github.com/user-attachments/assets/af5d7d1b-03b8-47d7-95c4-62f9c0c3fbac" />

<br>
<br>