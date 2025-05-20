# 📋 주간 보고 : Sprint 4

<br>

## 1. MVP 회고

- 체계적인 계획의 중요성과 커뮤니케이션 강화 필요
     - 회고를 통해 협업 속도 차이와 일정 공유 부족이 일정 지연의 핵심 원인임을 인식 --> 체계적인 계획을 통한 일정 관리가 필요함을 느낌
 
- 협업과 트러블 슈팅의 중요성
     - 협업을 통해 문제 해결 능력을 강화하고, 트러블슈팅의 신속함과 중요성을 다시 한 번 인식하게 되었음

| stack | retrospective | link |
| -- | -- | -- |
| FE | 1. 공용 컴포넌트 개발로 인한 일정 지연 <br> 2. 협업과 커뮤니케이션의 중요성 인식 | [Sprint 3 Retrospective : noah](https://github.com/100-hours-a-week/15-Leafresh-wiki/wiki/Sprint-3-retrospective-:-noah) <br> [Sprint 3 Retrospective : huni](https://github.com/100-hours-a-week/15-Leafresh-wiki/wiki/Sprint-3-retrospective-:-huni) 
| BE | 1. 도메인 중심의 구조적 설계와 보안 고려를 통해 시스템 안정성과 협업 효율성 향상 <br> 2. MVP 조기 완성과 통합 테스트를 통해 전체 기능의 품질을 확보 <br> (예외 응답의 일관성 부족은 개선이 필요한 부분) | [Sprint 3 Retrospective : wren](https://github.com/100-hours-a-week/15-Leafresh-wiki/wiki/Sprint-3-retrospective-:-wren)
| AI | 1. 계획의 중요성 <br> 2. 클린 코드와 코드 리뷰의 중요성 <br> 3. 협업에서 소통의 중요성 <br> 4. 트러블슈팅의 중요성 | [Sprint 3 Retrospective : kellyn](https://github.com/100-hours-a-week/15-Leafresh-wiki/wiki/Sprint-3-Retrospective-:-kellyn) <br> [Sprint 3 Retrospective : mac](https://github.com/100-hours-a-week/15-Leafresh-wiki/wiki/Sprint-3-Retrospective-:-mac)
| CL | 1. GCP 기반 인프라 구성 및 운영 경험 <br> 2. 디스코드 운영 알림 연동 및 이미지 처리 방식 개선 <br> 3. 기획 및 커뮤니케이션의 유연성 향상 필요성 인식 <br> 4. 개발 일정 지연에 따른 대응 전략 필요 | [Sprint 3 Retrospective : izzy](https://github.com/100-hours-a-week/15-Leafresh-wiki/wiki/Sprint-3-Retrospective-:-izzy) <br> [Sprint 3 Retrospective : andrea](https://github.com/100-hours-a-week/15-Leafresh-wiki/wiki/Sprint-3-retrospective-:-andrea)


<br>

## 2. Sprint 4 현재 진행 상황 보고

- 기간 : 2025.05.13(화) ~ 2025.05.19(월) [약 7일간 진행]

- 진행 내용 요약
     - 주요 기능 점검 및 배포 준비를 위한 통합 테스트 완료
     - 5.19 (어제) 디스콰이엇 프로덕트 릴리즈 완료
     - 사용자 피드백에 따른 유지 보수 진행중 

- 파트별 진행 내용 요약

     stack | overall goal | completed
     -- | -- | --
     FE | - QA 에러 핸들링 | - 모바일과 PC에서의 스타일 차이 개선<br> - 챗봇 상태에 따른 응답 에러 핸들링<br> - 전/후면 카메라 기능에 대한 전체적인 에러 핸들링<br> - 백엔드와의 응답 구조 최적화
     BE | - 마이페이지 관련 API 개발 및 MVP 에러 응답 구조 정비 | - 프론트 연동 테스트 및 관련 오류 수정<br>- MVP 파트 전체 에러 응답 구조 상수화 및 핸들링 완료<br>- 회원정보 조회/수정 API 구현 완료<br>- 마이페이지용 뱃지/나무 레벨 이미지 제작 중
     AI | - 테스트 & 성능 고도화 및 자체 모델 서빙 환경 구축 | - 챗봇 기능 단어 필터링 및 프롬프트 핸들링 완료<br> - 임베딩 데이터 수정<br> - 정교한 필터링 및 프롬프트 미세 조정
     CL | - 자동화된 배포 및 장애 대응을 위한 CI/CD와 인프라 환경 구축 | - sftp 자동화 구현 완료<br> - 수동 배포 스크립트 작성 완료<br> - CI 코드 작성 완료<br> - 테라폼 모듈 일부 완료 

<br>

## 3. Version 2 전체 목표 🌿

- 기간
     - Sprint 4 : 2025.05.12 (월) ~ 2025.05.25 (일) [2주간] --> 현재
     - Sprint 5 : 2025.05.26 (월) ~ 2025.06.15 (일) [3주간] --> 2025.06.16 (월) 디스콰이엇 v2 업데이트

- Sprint 4 목표
     - 서비스 안정성과 품질 확보를 위해 QA를 병행하며 유지보수 진행
     - AI 성능 고도화
          - 유닛 테스트를 통한 성능 확인
          - 정교한 필터링 및 프롬프팅 미세 조정 진행
          - 사용자 친화적 챗봇 기능 추가
     - 마이페이지 제작 ( + AI 주간 피드백 모델 추가)

- Sprint 5 목표
     - 커뮤니티 기능 제작 (게시글 포스팅)
     - 나뭇잎 상점 기능 제작
     - 타임딜 기능 제작
     - 메인페이지 변경 (내용 추가)
     - AI 모델 자체 서빙 (API -> LLaVA-13B / Mistral-7B 모델로 변경)

<br>

## 4. MVP 결과물

### [디스콰이엇에서 만나보기](https://disquiet.io/product/leafresh)

<img src="https://github.com/user-attachments/assets/f48bda6e-3ebf-4ec8-b498-f634b9b3fb60" width="800" />

### 👉🏻 MVP 시연 영상

(함께 보시죠 🍃)

<br>
<br>



