# 📋 주간 보고 : Sprint 3 -> Sprint 4

<br>


## 1. Sprint 3 내용 요약 🌿

- 기간 : 2025.04.28 (월) ~ 2025.05.11 (일) [2주간 진행]

- 진행 내용 요약
     - 전체 서비스의 MVP 기능 90% 구현 완료
     - 시스템 통합 및 테스트 완료
     - 배포 완료

- 내용 간단 요약
     - 체계적인 계획의 중요성과 커뮤니케이션 강화 필요
          - 회고를 통해 협업 속도 차이와 일정 공유 부족이 일정 지연의 핵심 원인임을 인식 --> 체계적인 계획을 통한 일정 관리가 필요함을 느낌 
     - 협업과 트러블 슈팅의 중요성
          - 협업을 통해 문제 해결 능력을 강화하고, 트러블슈팅의 신속함과 중요성을 다시 한 번 인식하게 되었음

     | stack | completed | not completed | retrospective |
     | -- | -- | -- | -- | 
     | FE | - 협업 개발 환경 세팅 (husky) <br> - 공용 컴포넌트 구축 <br> - 공용 커스텀 훅 제공 <br> - 이미지 촬영 모달 <br> - V2 피그마 디자인 <br> - 페이지 제작 <br> (챌린지 목록, 챌린지 생성 · 상세, 챌린지 사진 촬영) | - 챌린지 상세, 인증 내역 목록 <br> - 알림 확인 <br> - 메인 병합, 에러 체크 | 1. 공용 컴포넌트 개발로 인한 일정 지연 <br> 2. 협업과 커뮤니케이션의 중요성 인식 <br><br> [Sprint 3 Retrospective : noah](https://github.com/100-hours-a-week/15-Leafresh-wiki/wiki/Sprint-3-retrospective-:-noah) <br> [Sprint 3 Retrospective : huni](https://github.com/100-hours-a-week/15-Leafresh-wiki/wiki/Sprint-3-retrospective-:-huni) 
     | BE | [ Auth, Member, Challenge, Chatbot 도메인 개발 ] <br> - 프로젝트 셋팅 (프로젝트 생성 및 깃허브 연결) <br> - OAuth + JWT 하이브리드 구현 <br> - 개인 및 단체 챌린지 구현 <br> - 챗봇 구현 | - | 1. 도메인 중심의 구조적 설계와 보안 고려를 통해 시스템 안정성과 협업 효율성 향상 <br> 2. MVP 조기 완성과 통합 테스트를 통해 전체 기능의 품질을 확보 <br> (예외 응답의 일관성 부족은 개선이 필요한 부분) <br><br> [Sprint 3 Retrospective : wren](https://github.com/100-hours-a-week/15-Leafresh-wiki/wiki/Sprint-3-retrospective-:-wren)
     | AI | - 챌린지 이미지 인증 모델 구현 <br> - 챌린지 생성 검열 모델 구현 <br> - 친환경 챌린지 추천 챗봇 구현 | - | 1. 계획의 중요성 <br> 2. 클린 코드와 코드 리뷰의 중요성 <br> 3. 협업에서 소통의 중요성 <br> 4. 트러블슈팅의 중요성 <br><br> [Sprint 3 Retrospective : kellyn](https://github.com/100-hours-a-week/15-Leafresh-wiki/wiki/Sprint-3-Retrospective-:-kellyn) <br> [Sprint 3 Retrospective : mac](https://github.com/100-hours-a-week/15-Leafresh-wiki/wiki/Sprint-3-Retrospective-:-mac)
     | CL | - 헬스 체크 구성 <br> - Nginx 설정 적용 <br> - Discord 알림 연동 <br> - 수동 배포 및 롤백 전략 스크립트화 | 수동 스크립트 작동 여부 확인 | 1. GCP 기반 인프라 구성 및 운영 경험 <br> 2. 디스코드 운영 알림 연동 및 이미지 처리 방식 개선 <br> 3. 기획 및 커뮤니케이션의 유연성 향상 필요성 인식 <br> 4. 개발 일정 지연에 따른 대응 전략 필요 <br><br> [Sprint 3 Retrospective : izzy](https://github.com/100-hours-a-week/15-Leafresh-wiki/wiki/Sprint-3-Retrospective-:-izzy) <br> [Sprint 3 Retrospective : andrea](https://github.com/100-hours-a-week/15-Leafresh-wiki/wiki/Sprint-3-retrospective-:-andrea)



<br>


## 2. Sprint 3 주요 결과물 🌿

- 도메인 : https://leafresh.app/

- 배너 

     <img width="650" alt="image" src="https://github.com/user-attachments/assets/e513ea7b-6637-41a6-9a29-00dcbc231bb0" />


- 시연 영상 : 

     https://github.com/user-attachments/assets/d0c60e0d-1210-465b-9b86-e76d159e0700


<br>


## 3. Sprint 4 목표 🌿

- 기간 : 2025.05.12 (월) ~ 2025.05.25 (일) [2주간 진행]

- 목표
     - 사용자 피드백을 기반으로 전체 기능의 개선 및 안정성 보완
     - 기존 기능의 유지 보수 및 예외 처리 강화
     - 마이페이지 기능 신규 구현 및 연동 테스트 진행

<br>


## 4. Sprint 4 일정 🌿

stack | sprint 4-1 goal | sprint 4-2 goal
-- | -- | --
FE | - MVP 페이지 QA 및 에러 핸들링 <br> - 인증/인가 토큰 재발급 로직 구축 (feat next.js 미들웨어) <br> - 마이페이지 제작 (나뭇잎 상점 제외) | - 마이페이지  제작 마무리 (나뭇잎 상점 제외) <br> - 마이페이지 QA 및 에러 핸들링
BE | - 마이페이지 / 회원정보 수정 API 구현 → 인증된 사용자 기반 접근 제어, 닉네임 중복 처리, 이미지 업로드(GCS Presigned URL) 처리, 응답 캐시 전략 고려 <br> - SSE 도입 → 인증 기반 연결 유지 설계, 클라이언트 reconnect 전략 포함, 사용자별 큐 처리 구조 설계 <br> - 나뭇잎 상점 상품 관리 API (등록/수정/삭제) → 관리자 인증 처리, 상품 상태(판매중/품절) 상태머신 설계, 트랜잭션 처리 및 예외 응답 구조 정립 | - 타임딜 구현 → Redis Pub/Sub 기반 트래픽 분산 구조 설계, 시간 조건 기반 상태 전이 처리, 잔여 수량 동기화 보장 및 경합 처리, 구매 제한 로직 포함
AI | - test code 작성 후 MVP에 대한 성능 테스트 진행 <br> - 에러 처리 고도화 <br> - 챌린지 생성 검열 모델 자체 서빙 코드 구축 <br> - 챌린지 추천 챗봇 모델 자체 서빙 코드 구축 | - 에러 처리 고도화 <br> - 챌린지 이미지 인증 모델 자체 서빙 코드 구축 <br> - 사용자 주간 피드백 모델 자체 서빙 코드 구축 
CL | - Dev, Prod 환경 분리 구축 <br> - GPU 환경 준비 <br> - v2 인프라 비용 산정 <br> - GitHub 브랜치 전략 정리 | - Terraform 인프라 코드화 <br> - CI/CD 파이프라인 작동 확인 <br> - Terraform 기반 GCP 태그 설정


<br>




