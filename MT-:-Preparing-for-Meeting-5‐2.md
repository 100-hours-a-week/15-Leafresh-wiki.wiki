# 📋 주간 보고 : Sprint 5

<br>

## 1. Sprint 5 현재 진행 상황 보고 🌿

- 기간 : 2025.05.26(월) ~ 2025.06.04(수) [약 10일간 진행]
- 진행 내용 요약

     - 챗봇 코드 리팩토링 진행 -> 추천 결과 누르면 생성 가능하게 
     - 마이페이지 구현 완료 -> 프로필 카드 + 획득한 뱃지 + 주간 피드백 등 확인 가능 

          <img width="300" alt="image" src="https://github.com/user-attachments/assets/020d0dd6-72fe-4b5c-af95-02b8a44faecc" />

          <img width="250" src="https://github.com/user-attachments/assets/ab8f111a-4f27-4dc1-aef3-77ea3efb6f8e" />

     - 나뭇잎 상점 구현 완료

          <img width="300" alt="image" src="https://github.com/user-attachments/assets/83bcffd9-9b52-4721-84cd-3a1018d69262" />

     - FE : 구글 애널리틱스 (GA) 붙임 (사용자가 챌린지 생성을 잘 안함 -> 어디서 이탈하는지 확인하기 위해서)
     - polling -> SSE 변경 일부 진행 완료 (80%)
     - dev 환경 구축 (CI/CD)  
     - AI 모델 관련 진행상황 아래에서 상세 설명  
     
<br> 

## 2. 커뮤니티 기능 변경 사항 공유 🌿

- 기존에는 커뮤니티 기능이 독립적으로 존재했으나, 단체 챌린지 인증을 이미지 기반으로 통합 진행하도록 변경

     - 단체 챌린지 인증 시 이미지로 인증을 진행 (현재 O)

          <img width="400" alt="image" src="https://github.com/user-attachments/assets/fda54ad7-7d30-4f08-a8a3-db2ff124ff9e" />

     - 인증에 참여한 사용자의 이미지는 모든 사용자들이 열람할 수 있도록 전체 공개 (현재 O)
     - 이 부분을 더 직관적이고 소셜하게 표현하기 위해, 인스타그램 피드 형식으로 리디자인 진행 <br> ( → 좋아요 및 댓글 기능을 추가하여 상호작용 가능)

          <img width="300" alt="image" src="https://github.com/user-attachments/assets/f563e825-e864-4285-a8fa-2356c9e76470" />

          <img width="300" alt="image" src="https://github.com/user-attachments/assets/e9a483de-5b41-4d2e-a537-c7668076c886" />

     - 푸터의 피드 탭에 들어가서 게시물 확인 가능 

<br>

## 3. AI 자체 서빙 상황 공유 🌿

### 3.1. 현재 상황

prod | dev
-- | --
' MVP 시점에 사용한 API 기반 모델 구조 유지 <br> ' 코드 리팩토링 및 추가 모델 연동 완료 <br> ' 응답 품질 높음 | ' 자체 서빙 모델 구조로 전환 중 <br> ' 초기 모델의 성능 저하 문제 -> 프롬프팅 고도화 및 구조 개선 진행 중 <br> ' 응답 품질 매우 낮음 

### 3.2. 향후 계획

- dev 환경에서 자체 서빙 모델의 성능이 API 수준에 근접하거나 일정 수준 (80% 정도) 이상 도달 시 <br> -> prod 환경에 반영 및 전환 예정
- dev의 구조 개선과 prod 코드 리팩토링을 병행 진행 

<br>

## 4. Sprint 5 남은 일정 🌿

- 변경된 인증 피드 기능 적용 

- [통합 테스트] 다음 주부터 FE-BE-AI 간 통신 테스트 진행

- [에러 핸들링] 통합 테스트 결과 기반 에러 로깅 및 처리 방식 개선 

- [부하 테스트] Prod 환경 구축 이후 견딜 수 있는 최대 부하량 측정 진행

<br>






