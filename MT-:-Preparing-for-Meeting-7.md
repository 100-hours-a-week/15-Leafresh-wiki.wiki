# 📋 주간 보고 : Sprint 7

<br>

## 1. Sprint 6-2 진행 내용 🌱

- 기간 : 2025.06.23 (월) ~ 2025.06.29 (일)

| stack | 완료한 작업 (Done) | 미완료 작업 (Not Done) |
|--|--|--|
| FE | - v2 자체 QA 적용 <br> -  이미지 호스팅 경로 수정 | - 정적 요소 최적화(이미지, 폰트) |
| BE | - 단체 인증 제출/결과 흐름을 GCP Pub/Sub 구조로 리팩토링<br>- DLQ 메시지 수신 후 DB 저장 구조 구현<br>- 인증 결과 수신 처리 로직에 에러 응답 처리 분기 추가 | - BE <-> AI 인증 흐름 GCP Pub/Sub 테스트 |
| AI | - 비동기 방식 -> Pub/Sub을 활용한 메시지 큐 전송 방식으로 변경 <br> - 모델 고도화 | - 병렬 처리 <br> - Mistral-7B 모델 vllm 적용 |
| CL | - k8s 도입 준비 및 EKS 연동 적용 <br> - v2 PROD 환경 새로운 GCP으로 이전 완료  | - v2 PROD 환경 CI/CD 수정 <br> - 모니터링 시스템 구성 중 |

<br>

## 2. Sprint 6-2 주요 변경점 🌿

**FE**
- v2 자체 QA 진행

**BE**
- 인증 흐름에 GCP Pub/Sub 적용 완료
- DLQ 메시지 수신 → DB 저장 구조 설계 및 구현
- 인증 결과 수신 시 오류 코드 분기에 따라 재요청 대상 구분 로직 추가
- 인증 요청/응답에 대한 로깅 및 오류 케이스 대응 로직 고도화

**AI**
- 비동기 방식 -> Pub/Sub을 활용한 메시지 큐 전송 방식으로 변경

**CL**
- Kubernetes 도입을 위한 EKS 환경 연동 적용 (Terraform 코드 작성 중)  
- 모니터링 시스템 구성 진행 중:  
  - 각 서비스 VM에 Node Exporter 및 Application Exporter 설치 완료  
  - 모니터링 전용 VM에 Prometheus + Grafana 설치 완료

<br>

## 3. Sprint 7 진행 예정 사항 🌿

- 기간 : 2025.06.30 (월) ~ 2025.07.06 (일)

| stack | Sprint 7 목표 | 예상 소요 기간 |
|--|--|--|
| FE | - 이미지 최적화<br>- 폰트 최적화<br>- 렌더링 최적화 | 1. 2일<br>2. 1일<br>3. 2일 |
| BE | - Grafana/Prometheus 클라우드 연동 후 캐시 테스트<br>- 쿼리 최적화<br>- 테스트 코드 작성 | 1. 2일 <br> 2,3. 병럴 작업 |
| AI | - 일부 모델에 대해서 모델 추론 병렬 처리 진행 <br> - vllm 설치 및 연동 | 1. 1일 <br> 2. 2일 |
| CL | - PROD 환경 CI/CD 연결 및 모니터링 연동 마무리 <br>- EKS 인프라 관련 Terraform 코드 작성 완료 <br>- DEV 환경 AWS 이전 및 Helm + Argo CD 기반 테스트 배포 완료 | 1. 1일<br>2. 3일<br>3. 3일 |