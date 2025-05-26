# 📋 주간 보고 : Sprint 4 -> Sprint 5

<br>

## 1. Sprint 4 내용 요약 🌿

- 기간 : 2025.05.12 (월) ~ 2025.05.25 (일) [2주간 진행]

- 진행 내용 요약
     - QA 과정을 통해 오류 수정
     - 사용자 피드백을 반영하여 UI 및 예외 케이스에 대한 보완 작업 진행
     - 유지 보수를 중심으로 안정성과 완성도를 높이는 데 집중

- 내용 간단 요약
     - (내용 추가)

          | stack | completed | not completed |
          | -- | -- | -- |
          | FE | - 유저 피드백 반영 (디자인, 기획) <br> - 마이페이지 제작 (70%)  | 마이페이지 제작 |
          | BE | | |
          | AI | - MVP 기준으로 censorship & verify 모델에 대한 유닛 테스트 진행 <br> - 테스트 결과를 기반으로 코드 리팩토링 수행 <br> (MVP 기준 모델 성능 각각 66.0% -> 96.0%, 75.71% -> 98.68%로 향상) <br> - chatbot 모델 유지 보수 및 크롤러 적용 | - |
          | CL | **MVP 1차 아키텍처 유지보수** <br> &nbsp;&nbsp;- 서버 내부 에러 처리, 비용 알림 로직 개선 <br> &nbsp;&nbsp;- Scouter 연동 및 재부팅 자동 실행 설정 <br> &nbsp;&nbsp;- MySQL 백업, 부하 테스트(k6), 장애 대응 문서 작성 <br> **인프라 자동화** <br> &nbsp;&nbsp;- CI/CD 파이프라인 구성 (Docker & 소스 기반) <br> &nbsp;&nbsp;- 자동 배포 및 긴급 대응 스크립트 테스트 <br> **Terraform 기반 MVP 2차 인프라 관리** <br> &nbsp;&nbsp;- DEV 및 GPU 서버 코드 완성| - PROD 환경 인프라 코드 진행 중  |

<br>

## 2. Sprint 4 주요 성과 🌿

- 디스콰이엇 프로덕트 랭킹 진입

     - 트랜딩 프로덕트 1위 달성 (잠시)

          <img width="300" alt="디스콰이엇 트렌딩 프로덕트 1위" src="https://github.com/user-attachments/assets/42f9c033-21d5-4c5d-8271-82af48bb653d" />

     - 지난 주간 프로덕트 2위 기록 

          <img width="700" src="https://github.com/user-attachments/assets/ab2c268e-96f4-420b-bc3a-13fa9eafebfe">

- MVP 출시 후 실사용자 약 3n명 확보 

     - 로그인 없이 챗봇 포함 주요 기능 사용 가능 -> 집입 장벽 낮은 구조가 긍정적으로 작용 
     - 단체 챌린지를 생성하기 보다는 개인 챌린지에 대한 참여율이 높았음 
          - 개인 챌린지처럼 단체 챌린지의 일부를 사전에 생성하는 전략을 통해 진입 장벽을 낮추어 참여율을 높일 계획

- 이벤트 기획 착수 (이 부분은 상의가 필요)

     - 실 사용자 100명 돌파 시, 참여자 중 20명을 추첨하여 커피 쿠폰 증정 이벤트를 기획 중
     - version2 배포 직후 시작하는 방향으로 내부 논의 예정

<br>

## 3. Sprint 5 목표 🌿

- 기간 : 2025.05.26 (월) ~ 2025.06.15 (일) [3주간 진행]

- 목표
     - 비동기 구조 : polling 형식 -> SSE 변경
     - 기능 추가 : 마이페이지, 나뭇잎 상점 (타임딜), 커뮤니티 
     - 기존 AI 모델 자체 서빙으로 변경 : API -> LLaVA-13B, Mistral-7B
     - AI 모델 추가 : 사용자 주간 피드백 모델 

--> 지속적인 기능 확장과 커뮤니티 기능을 기반으로 신규 사용자 유입 및 기존 사용자의 활동 지속률을 높이는 것을 목표로 합니다.

<br>

## 4. Sprint 5 일정 🌿

- 2주 [sprint 5-1,2] : 기능 추가 및 개선 작업 진행

     stack | sprint 5-1 goal | sprint 5-2 goal
     -- | -- | --
     FE | - SSE 적용 <br> - 나뭇잎 상점 도메인 도입 <br> - 게시판 도메인 도입  |  - 코드 리펙토링 <br> - 렌더링 최적화 <br> - 테스팅 도입 (E2E, StoryBook)
     BE | |
     AI | - 모델 자체 서빙 환경 구축 <br> - SSE 적용 <br> - verify model 자체 서빙 코드 구현 <br> - chatbot model 자체 서빙 코드 구현 | - censorship model 자체 서빙 코드 구현 <br> - feedback model 자체 서빙 코드 구현 <br> - v2.1 unit test 진행 
     CL | - MVP 1차 서버 다른 GCP 계정으로 마이그레이션 <br> - MVP 2차 CI/CD 파이프라인 작동 확인  <br> - DEV 환경 및 GPU 서버 Terraform 코드 정상 작동 확인  <br> - PROD 환경 및 GPU 서버 Terraform 코드 작성 완료   | - PROD 환경 및 GPU 서버 Terraform 작동 확인  <br> - MVP 2차 모니터링 시스템 도입 (Scouter, GCP Alert 등)  <br> - v2 환경에 Secret Manager 적용  <br> &nbsp;&nbsp;- TLS 인증서, `.env` 보안 설정 관리

- 1주 [sprint 5-3] : 에러 핸들링 및 안정화 

<br>



