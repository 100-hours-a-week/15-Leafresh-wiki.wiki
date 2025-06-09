
# 📋 주간 보고 : Sprint 5

<br>

## 1. 저번 주 진행 내용 🌿

- 기간 : 2025.06.02 (월) ~ 2025.06.08 (일)

- 진행 내용 요약

    | stack | completed | not completed |
    | -- | -- | -- |
    | FE | - 각 도메인 UI 구성 (나뭇잎 상점 탭, 마이페이지 탭, 인증 탭)<br> - 메인페이지 디자인 대격변|  - API 테스트 및 QA (+챗봇 SSE AI<->BE<->FE 연동) |  
    | BE |- v2 서비스 코드에 대한 테스트 코드 대부분 완료<br>- 도메인별 연동 구조 정리 및 테스트 준비 |- API 연동 테스트<br>- 테크스펙/비동기 처리 구조 등 문서화|
    | AI | - LLaVA 모델을 활용한 자체 서빙 코드 구현 완료 <br> - SSE 스트리밍 테스트 완료 | - 챌린지 생성 검열 모델 코드 연결 필요 <br> - Mistral 모델을 활용한 챗봇 자체 서빙 코드 구현 |
    | CL |- 테라폼을 이용한 Dev 환경 구축 완료 <br> - CI/CD 구현 완료 및 Dev 환경 연결 완료 <br> - 버저닝 방식 수정 <br> - GCP Secret Manager 연동 완료| - Prod 환경 Terraform으로 구축 <br> - HashiCorp의 Vault 적용 |

<br>

## 2. Sprint 5-2 주요 변경점 🌿
### 메인 페이지 리모델링

<img width="800" alt="image" src="https://github.com/user-attachments/assets/bc86fae7-cf39-42f1-b07e-c1795a97f6ce" />

### 나뭇잎 상점, 인증 피드, 마이 페이지, SSE (챗봇) 도입

나뭇잎 상점
<br>
<img width="325" alt="image" src="https://github.com/user-attachments/assets/0d72ac9f-ca28-4040-a74e-9094725caf8c" />

인증 피드
<br>
<img width="325" alt="image" src="https://github.com/user-attachments/assets/57325aaf-aed3-4a2a-b669-65738f4de7b7" />



<br>

## 3. Sprint 5-3 진행 중인 사항 🌿

- 기간 : 2025.06.09 (월) ~ 2025.06.15 (일)

- 목표

    | stack | 목표 | 예정 소요일 |
    | -- | -- | -- |
    | FE | 1. API 연동 및 QA 테스트 <br> 2. 챗봇 SSE 기능 구현 <br> 3. FSD구조 디렉토리 리펙토링 | 1. 3일 <br> 2. 3일 <br> 3. 2일 |
    | BE |1. API 연동 테스트<br>2. 미작성된 테스트 코드 작성<br>3. 비동기 아키텍처 및 도메인 중심 테크스펙 문서화| 전 작업 병렬 진행 (sprint 5-3) |
    | AI | 클라우드 배포 후 에러 핸들링 진행중 | 약 4-5일 예상 |
    | CL |1. Prod 환경 구축 및 Blue-Green 테스트 <br> 2. Vault 적용 및 CI/CD에 반영 <br> 3. 모니터링 시스템 (Grafana + Prometheus + etc..) <br> 4. Prod 환경 부하테스트 |1. 3일 <br> 2. 1일 <br> 3. 2~3일 <br> 4. 1일|

<br>

## 4. Sprint 6 진행 예정 상황 🌿
stack | sprint 6-1 목표 | 
-- | -- |
FE |- ISR 활용 <br> - 렌더링 최적화 <br> - 테스트 코드 작성 |
BE |- 버그 픽스 및 성능 최적화 <br> - 피드백 수집 후 기능 개선 사항 적용 <br> - 도메인 테크스펙 및 비동기 아키텍처 문서 정리 |
AI | 1. Image <br> - 테스트 케이스 추가 후 v2에 대한 유닛 테스트 진행 <br> - 코드 리팩토링 및 파인튜닝 시도 예정 (데이터셋이 존재하지 않음 -> 생성 필요) <br> 2. Text/LLM <br> - 텍스트 모델 (censorship, chatbot, feedback) 테스트 및 개선 작업 진행 | 
CL |- Prod 환경 공식 배포 <br> - v2용 구축 보고서, 트러블슈팅 로그 문서 작성 <br> - v3용 AWS EKS 도입 준비 |


<br>


