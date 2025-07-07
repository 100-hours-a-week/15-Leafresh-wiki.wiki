# 📋 주간 보고 : Sprint 8

<br>

## 1. Sprint 7 진행 내용 🌱

- 기간 : 2025.06.30 (월) ~ 2025.07.06 (일)

| stack | 완료한 작업 (Done) | 미완료 작업 (Not Done) |
|--|--|--|
| FE |  |  |
| BE | - 테스트 커버리지 40% 달성<br>- 피드백 도메인 GCP Pub/Sub 기반 비동기 처리 적용<br>- 피드백 생성/결과 수신 흐름 통합 리팩토링<br>- @Async 방식 제거 및 비동기 메시지 큐로 완전 전환| - 코드 리뷰사항 적용 |
| AI | - 일부 AI 모델에 대해서 멀티프로세싱을 통한 병렬 처리 | - Multi GPU 환경에서 모델 Test 진행|
| CL |- v3용 테라폼 작성 및 생성 준비 완료 |- v2 dev 환경 모니터링 진행 중 |

<br>

## 2. Sprint 7 주요 변경점 🌿

**FE**


**BE**
- 피드백 도메인에 GCP Pub/Sub 기반 비동기 구조 적용
- 피드백 생성 요청 시 “처리 중” 응답 제거 → 비동기 큐 전송으로 단순화
- 테스트 커버리지 40% 달성 (주요 서비스 단위 테스트 강화)

**AI**
- 피드백 기능에 대해서 Pub/Sub 도입 : AI<->BE 메시지 큐 기반의 통신 진행 

**CL**
- 로드 밸런서 분산 기능 적용 &rarr; FE, BE를 하위 도메인 및 API로 분리

<br>

## 3. Sprint 8 진행 예정 사항 🌿

- 기간 : 2025.07.07 (월) ~ 2025.07.20 (일)

| stack | Sprint 8 목표 | 예상 소요 기간 |
|--|--|--|
| FE | | |
| BE | - 테스트 커버리지 50% 이상 확보<br>- 인증 피드 통계 기능 리팩토링<br>- 문서화 | Sprint 8 병렬 작업 |
| AI | - Multi GPU 기반의 LLaVA 모델 Test 진행 | 2-3일 |
| CL | - v3용 AWS 아키텍처 리소스 생성 후 v2에서 마이그레이션<br> - v3 아키텍처 및 구축 보고서 문서화 | 3~4일<br> 1~2일 |


---
# 잠깐!

<div align="center">
  <img src="https://github.com/user-attachments/assets/091842b2-b4d5-4900-99d3-eb4c34e7b841" alt="qrcode_leafresh app" />
</div>


