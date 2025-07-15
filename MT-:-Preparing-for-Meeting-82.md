# 📋 주간 보고 : Sprint 8-2

<br>

## 1. Sprint 8-2 진행 내용 🌱

- 기간 : 2025.07.07 (월) ~ 2025.07.13 (일)

| stack | 완료한 작업 (Done) | 미완료 작업 (Not Done) |
|--|--|--|
| FE | 1. SSR 이후 불필요한 Refetching 제거 <br> 2. 특가간 발생한 에러 핸들링 <br> 3. 타임딜 시작 가이드라인 제공  | 1. 로그인 필요 경로의 인증 여부 확인 로직을 클라이언트 -> 미들웨어로 변경 <br> 2. 힙 메모리가 OOM되는 이슈 |
| BE | 1. 나무 레벨업 로직 수정 <br> 2. SSE 설계 | 1. 타임딜 동시성 테스트 시나리오 설계 및 실행 |
| AI | 1. 사용자 피드백 반영 <br> (ex. 챌린지 이미지 인증 프롬프팅 고도화) |  |
| CL | 1. Prometheus + Grafana 모니터링 시스템 구축  <br> 2. PROD 환경 CI/CD 파이프라인 수정 <br> 3. AWS 인프라 구축 (EC2, SQS, SNS, S3, CloudWatch, ACM)  | 1. Pub/Sub 메시지 흐름에 대한 모니터링 연동 |

<br>

## 2. Sprint 8-2 주요 변경점 🌿

### FE

1. 타임딜 상황에서 가이드라인 제공 

    <img width="230" height="517" alt="image" src="https://github.com/user-attachments/assets/2baec576-7e16-473c-8fbd-56eda20ae61e" />

2. SSR 이후 클라이언트에서 정보 재요청 보내는 경우 핸들링

    - `prefetchQuery`로 데이터를 SSR을 구현하여, 데이터를 불러왔음에도 불구하고 클라이언트에서 데이터를 재요청하는 오류 해결

        [트러블 슈팅 내용](https://github.com/100-hours-a-week/15-Leafresh-wiki/issues/98)

[이전 - 32번 클라이언트 요청 존재]

<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/fe1121b6-46c2-4e75-a07f-e2761bed1001" />


[이후 - 32번 클라이언트 요청 삭제]

<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/f4fd4b39-217d-4b7a-8127-8db031f8721f" />



### BE

### AI

### CL

- Prometheus와 Grafana를 연동해 모니터링 시스템 구축

    <img width="750" height="400" alt="스크린샷 2025-07-14 오후 9 24 09" src="https://github.com/user-attachments/assets/2055385d-7145-4c41-9d51-ee012fee9d0c" />

    <img width="750" height="400" alt="스크린샷 2025-07-14 오후 9 27 06" src="https://github.com/user-attachments/assets/d8f55e0a-9233-4eb6-a723-83d3dc664b5b" />


<br>

## 3. 남은 Sprint 8 진행 예정 사항 🌿

- 기간 : 2025.07.14 (월) ~ 2025.07.20 (일)

| stack | Sprint 8 목표 | 예상 소요 기간 |
|--|--|--|
| FE | 1. 힙 메모리 OOM 해결 <br> 2. 렌더링 최적화 <br> 3. 번들링 최적화 | 1. 1일 <br> 2. 3~4일 <br> 3. 3일 |
| BE | 1. 타임딜 구매 로직 동시성 테스트 <br> 2. 동시 구매 시 분산락/캐시 동기화 안정성 검증 <br> 3. GCP → AWS 이전 (RDS, S3, SQS 등)  | 1,2. 2일 <br> 3. 병렬 작업 |
| AI | 1. GCP -> AWS (Cloud Pub/Sub -> SQS + SNS, GCS -> S3) <br> 2. AWS 연동 테스트 진행 | 1. 1-2일 <br> 2. 1일 |
| CL | 1. Helm 서비스 템플릿 구성, Argo CD GitOps 기반 자동 배포 |  |
