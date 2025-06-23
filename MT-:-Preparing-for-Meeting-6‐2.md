
# 📋 주간 보고 : Sprint 6

<br>

## 1. 저번 주 진행 내용 🌿

- 기간 : 2025.06.16 (월) ~ 2025.06.22 (일)

- 진행 내용 요약

    | stack | completed | not completed |
    | -- | -- | -- |
    | FE | - 전체 구조 리팩토링 진행 <br> - v2 기능 self-qa 진행 <br> - 롱폴링 전역화 <br> - 롱폴링 -> SSE 전환 |  |  
    | BE | - Redis 분산락 <br> - UTC/KST 오류 수정 | - |
    | AI | - chatbot & feedback 모델 양자화(4비트) 구현 및 트러블 슈팅 <br> - 챌린지 생성 검열 모델 유닛 테스트 및 유지 보수 + pub/sub 로직 변경 <br> - 자체 모델 성능 최적화 | - chatbot vLLM 적용 & 파인튜닝 |
    | CL |-prod 환경 구축 완료 (LB, 모니터링, Cloud SQL 등 도입)<br>-v2용 구축 보고서 작성 완료<br>-AWS 마이그레이션 준비를 위한 계정 생성 | -prod용 CI/CD 구축 미흡 |

<br>

## 2. Sprint 6-1 주요 변경점 🌿

**FE**
- 프로젝트 구조 FSD 방식으로 리팩토링

**BE**
- AI와 통신 방식 변경
- UTC/KST

**AI**
- Cloud Pub/Sub 구현 로직 변경 (AI-BE 통신 방식 변경)
- 자체 모델 리팩토링 -> 모델 성능 향상

**CL**
- docker 환경 구성 완료
- TCP 로드밸런서 사용한 FE-BE 연결

<br>

## 3. Sprint 6-2 진행 중인 사항 🌿

- 기간 : 2025.06.23 (월) ~ 2025.06.29 (일)

- 목표

    | stack | 목표 | 예정 소요일 |
    | -- | -- | -- |
    | FE |1. PWA 적용 <br> 2. 이미지 최적화| 1. 2일 <br> 2. 4일 |
    | BE |1. AI와 Pub/Sub 관리 <br> 2. 쿼리 최적화 | 1. 1일 <br> 2. 6일
    | AI |1. chatbot vLLM 적용 <br> 2. Mistral 모델 파인튜닝 <br> 3. 전체 코드 최적화 <br> 4. 챌린지 이미지 인증 모델 성능 테스트 |1. 1일 <br> 2. 3일 <br> 3. 1일 <br> 4. 2-3일 |
    | CL |1. prod 환경 CI/CD 연결 <br> 2. GCS &rarr; S3 마이그레이션 <br> 3. k8s 도입 준비 및 EKS 연계 적용 <br> 4. ArgoCD, Helm 도입 |1. 2일 <br> 2. 1일 <br> 3. 4일 <br> 4. 2일 |

<br>

## 4. Sprint 7 진행 예정 사항 🌿
stack | sprint 7 목표 | 
-- | -- |
FE | - 폰트 최적화<br>- 렌더링 최적화 |
BE | - 알림 고도화<br>- 쿼리 최적화 |
AI |- 세션별 사용자 대화기반 답변기능 구현<br> | 
CL |-모니터링 서비스 AWS 환경에 적용<br>-다중계정 환경 구성<br>-Terraform 적용|


<br>

<img src="https://github.com/user-attachments/assets/6ddc7667-3ad3-4b6d-bda9-b19a4555e0c0" width="500">

