## 목차
- [1단계 | Big Bang 방식 수작업 배포 설계](#Cloud Wiki 1단계: Big Bang 방식 수작업 배포 설계)
- [2단계 | CI 파이프라인 구축 설계](#Cloud Wiki 2단계: CI 파이프라인 구축 설계)
- [3단계 | CD 파이프라인 구축](#Cloud Wiki 3단계: CD 파이프라인 구축)

<br>

# 🌩️ leafresh Cloud Infra Wiki

이 위키는 프로젝트의 클라우드 인프라, CI/CD, IaC, 보안 및 운영 관련 전반적인 내용을 문서화한 공간입니다. 각 섹션은 실제 구성 시 참고할 수 있도록 다이어그램, 도구, 정책 등을 포함하고 있습니다.

---

## 📐 01. 아키텍처 개요

### 시스템 구성도

- 모놀리식 → 마이크로서비스 전환 고려
- VPC, 서브넷, NAT, 인터넷 게이트웨이 구성
- Bastion Host / Load Balancer / DB / Object Storage 등

### 네트워크 구성

- Public / Private Subnet 분리
- 서브넷 간 라우팅 정책 정의
- 보안 그룹 / NACL 구성

### 서비스 흐름

1. 사용자가 Load Balancer 접근
2. 서비스는 컨테이너 내부로 라우팅
3. 백엔드는 RDS 및 외부 API 호출
4. 결과는 캐시 or 직접 응답

---

## 🧪 02. 환경 구성

### 환경 구분

| 환경      | 목적         | 특징                     |
|-----------|--------------|--------------------------|
| Dev       | 개발용       | 자유로운 실험 가능       |
| Staging   | 테스트       | 운영 환경과 유사         |
| Prod      | 실제 서비스  | 고가용성, 보안 최우선    |

### 환경별 리소스 예시

- S3 버킷: `myapp-dev-*`, `myapp-stg-*`, `myapp-prod-*`
- EKS 클러스터: `eks-dev`, `eks-stg`, `eks-prod`
- DB 인스턴스: 스테이징은 RDS 테스트 클래스 사용

---

## 🚀 03. 배포 전략 및 CI/CD

### 파이프라인 개요

```
개발자 → Git Push
         ↓
 GitHub Actions → 도커 빌드 & 이미지 Push
         ↓
     Helm 변경 → GitOps Repo 반영
         ↓
       Argo CD 자동 Sync
```

### GitHub Actions

- `.github/workflows/deploy.yml`
- 주요 단계: Lint → Test → Build → Push → Notify

### Argo CD

- App of Apps 패턴 사용
- 자동/수동 Sync 제어
- Health Check 기반 롤백

### 배포 전략

- **Staging**: 롤링 배포
- **Production**: 블루그린 or 카나리

---

## 📦 04. Docker 및 컨테이너 관리

### Dockerfile 표준

- 멀티 스테이지 빌드
- 취약점 스캔: Trivy, Grype

### 이미지 관리

- 레지스트리: AWS ECR or GitHub Packages
- 태깅 정책: `latest`, `dev-<hash>`, `release-<ver>`

### 실행환경

- EKS + Helm + ArgoCD 연동
- 리소스 제한: CPU/Memory 설정 명확히

---

## 🏗️ 05. IaC 및 Terraform

### 디렉토리 구조 예시

```
terraform/
├── modules/
│   ├── vpc/
│   └── eks/
├── environments/
│   ├── dev/
│   └── prod/
└── backend.tf
```

### 모듈화 전략

- 재사용 가능한 공통 모듈 구성
- `locals` / `outputs` 활용

### 상태 관리

- 원격 backend: S3 + DynamoDB
- 환경별 workspace 사용

---

## 🩺 06. 모니터링 및 관측성

### 주요 도구

| 목적        | 도구              |
|-------------|-------------------|
| Metrics     | Prometheus, CloudWatch |
| Logs        | Loki, EFK stack   |
| Tracing     | Tempo, Jaeger     |

### 알림 시스템

- Slack 연동
- AlertManager 룰 정의

---

## 🔒 07. 보안 설계

### IAM 정책

- 최소 권한 원칙 (Least Privilege)
- Role 기반 접근 제어 (RBAC)

### Secrets 관리

- AWS Secrets Manager or SOPS
- GitHub Actions에 Mask 처리

### 네트워크 보안

- 보안 그룹 제한
- DB 접근은 Bastion Host 통해서만

---

## 💥 08. 재해 복구 및 백업

### 복구 전략

- RTO: 1시간 내
- RPO: 5분 내

### 백업 구성

- RDS 자동 백업
- S3 버전 관리 + 수명 주기 정책
- Terraform 상태파일 주기적 백업

### 시나리오 예시

- DB 장애 → 스냅샷 복원 후 재연결
- 리전 장애 → DR 리전에 템플릿 기반 재구성

---

## 🛠️ 09. 운영 가이드

### 신규 서비스 배포

1. GitHub PR 생성
2. 리뷰 및 머지
3. CI → CD 파이프라인 자동 실행

### 인프라 변경 절차

- Terraform 변경 PR → `plan` 결과 확인 → 머지 후 `apply`

### 장애 대응

- Prometheus Alert → Slack
- `kubectl logs` + `describe`로 1차 확인
- 필요 시 롤백

---

## 🧰 10. 사용 도구 및 버전

| 도구         | 버전      | 설명                          |
|--------------|-----------|-------------------------------|
| Terraform    | 1.6.x     | IaC 구성                      |
| Helm         | 3.x       | Kubernetes 패키징             |
| Argo CD      | 2.x       | GitOps CD                     |
| GitHub Actions | 최신     | CI / 릴리스 자동화           |
| Prometheus   | 2.x       | 모니터링 시스템               |
| Grafana      | 9.x       | 시각화 대시보드               |
| Trivy        | 최신      | 컨테이너 이미지 보안 스캔    |

---

## 📎 참고 링크

- [Argo CD 공식 문서](https://argo-cd.readthedocs.io/)
- [Terraform 베스트 프랙티스](https://developer.hashicorp.com/terraform)
- [GitHub Actions 문서](https://docs.github.com/actions)

#Cloud Wiki 1단계: Big Bang 방식 수작업 배포 설계

# 수작업 배포 아키텍처 다이어그램

<img width="645" alt="스크린샷 2025-04-15 오후 8 06 54" src="https://github.com/user-attachments/assets/2eb05e3f-78a1-4a9a-9faf-972157139c33" />


<br>

# 배포 절차 설명서 


<br>

## 담당자 및 역할

- **아키텍처 설계 및 콘솔 구성: Izzy Lee**  
- **유지 보수 및 운영 지원: Andrea Jeon**

<br>

## 단계별 인프라 구성 절차 (GCP 콘솔)



### 0단계: IAM 계정 추가 및 권한 부여, IAP 설정

- **작업 내용:**

  1. IAM 계정 추가 및 권한 부여 (Compute Instance Admin, Storage Admin, CloudSQL Admin 등)
  2. IAP (Identity-Aware Proxy) 활성화
  3. IAM 계정별로 IAP 접근 권한 부여 

- **소요 시간:** 약 10분

<br>

### 1단계: VPC 및 서브넷 구성

- **작업 내용:**
  1. VPC 생성 (bigbang)
  2. 서브넷 2개 생성 
  -- public-subnet (외부 IP 허용)
  -- private-subnet (외부 IP 없음)
  3. 리전: asia-northeast3 (Seoul)/ 서브넷 CIDR 블록 지정

- **소요 시간:** 약 5분

<br>

###  2단계: 방화벽 규칙 설정

- **작업 내용:**
  1. 포트 22(SSH): IAP용 인바운드 규칙 생성 (35.235.240/20 허용, 태그:iap-access)
  2. 포트 80/443(HTTP/HTTPS): 프론트엔드만 0.0.0.0/0 허용 (태그:web)

- **소요 시간:** 약 5분

<br>

###  3단계: GCE 인스턴스 생성 (Frontend, Backend, AI)

- **작업 내용:**

  1. GCE 인스턴스 3개 생성 (frontend-instance, backend-instance, ai-instance)
  2. frontend-instance: public-subnet 연결, 외부 IP O, 태그:web, iap-access
  3. backend-instance: private-subnet 연결, 외부 IP X, 태그: iap-access
  4. ai-instance: private-subnet 연결, 외부 IP X, 태그: iap-access

- **소요 시간:** 약 7분

<br>

###  4단계: Cloud Router 생성 

- **작업 내용:**

  1. Cloud Router 생성(bigband-router) 
  2. 네트워크: 생성한 VPC (bigbang) 선택
  3. 리전: asia-northeast3 (Seoul) 선택 (서브넷(private-subnet)과 동일하게) 

- **소요 시간:** 약 3분

<br>

###  5단계: Cloud SQL 인스턴스 생성 

- **작업 내용:**

  1. MySQL 인스턴스 생성 (leafresh-db)
  2. 네트워크 설정 → VPC 네트워크(private IP) 선택 → bigbang 연결
  3. 리전: asia-northeast3 (Seoul) 선택 (서브넷(private-subnet)과 동일)

- **소요 시간:** 약 5분

<br>

###  6단계: Cloud Storage 버킷 구성

- **작업 내용:**

  1. 인증 이미지 저장용 GCS 버킷 생성(leafresh-auth-img)
  2. 버킷 위치: asia-northeast3 (Seoul) 선택 
  2. 접근 권한 부여: Backend, AI GCE에 부여 (IAM 역할 추가) 

- **소요 시간:** 약 4분

<br>

###  7단계: Cloud NAT 설정

- **작업 내용:**

  1. NAT 게이트웨이 생성 (leafresh-nat)
  2. Cloud Router 선택: 4단계에서 작업한 bigband-router 선택
  3. 리전 선택: asia-northeast3 (Seoul)
  4. NAT IP 설정 -> "자동으로 외부 IP 주소 할당" 선택 
  5. 서브넷 및 인스턴스 매핑:
	•	NAT 대상 서브넷: private-subnet
	•	NAT를 사용할 인스턴스: backend-instance, ai-instance

- **소요 시간:** 약 2분

<br>

###  8단계: Cloud DNS 도메인 연결

- **작업 내용:**

  1. Cloud DNS에서 Public Hosted Zone 생성
  2. A 레코드 추가
  3. 도메인 등록 기간 (Google Domains, Namecheap 등)에 
     - Cloud DNS에서 발급받은 NS 레코드 값을 입력하여 네임서버 연결 

- **소요 시간:** 약 2분

<br>

### ✅ 배포 체크리스트

|   단계 | 항목                          | 담당자   | 상태   |
|-------:|:------------------------------|:---------|:-------|
|      0 | IAM 권한 설정 완료            | Izzy Lee | ☐      |
|      1 | VPC/서브넷 생성 완료          | Izzy Lee | ☐      |
|      2 | 방화벽 설정 완료              | Izzy Lee | ☐      |
|      3 | GCE 인스턴스 생성 완료        | Izzy Lee | ☐      |
|      4 | Cloud Router 생성 및 NAT 설정 | Izzy Lee | ☐      |
|      5 | Cloud SQL 구성       | Izzy Lee | ☐      |
|      6 | Cloud Storage 구성       | Izzy Lee | ☐      |
|      7 | GCS 버킷 및 권한 구성         | Izzy Lee | ☐      |
|      8 | Cloud DNS 연결 설정           | Izzy Lee | ☐      |

<br>

<br>

# 도입 배경 및 한계 분석



## 도입 배경
   Leafresh MVP 1차는 전체 인프라 구성과 서비스 배포가 동시에 이루어져야 하며,  
   MVP 단계 특성상 단일 시점(Big Bang) 배포가 가장 적합하다고 판단해 적용하였습니다.

- 빠른 인프라 구성을 위해 Terraform 등의 자동화 도구 대신 GCP 콘솔 수작업을 선택
- 인프라 구조가 비교적 단순하고, GCP 콘솔을 통해도 안정적 구성 가능
- 자동화 배포는 장기적으로 고려되지만, MVP 초기에는 설계와 기능 검증이 우선
- 서비스 구성 요소 간 상호 의존성이 높아 분리 배포가 어렵고, 하나의 통합 배포가 효율적
- 전체 배포 주기: **일 1건 이하**, 수작업으로도 통제 가능하며 빠른 피드백 가능



### 현재 인프라 상황

- GCE 인스턴스(Frontend, Backend, AI)와 Cloud SQL은 모두 동일한 VPC 내부에 구성되어 있으며, 내부 IP를 통해 서로 통신함
- Frontend 인스턴스는 public-subnet에 위치하며 외부 IP를 갖고 있어, 일반 사용자들은 Cloud DNS를 통해 도메인 기반으로 접속할 수 있음 
- Backend와 AI 인스턴스는 private-subnet에 위치하고 외부 IP없이 생성되었으며, IAP (Identity-Aware Proxy)를 통해 보안 접속이 이루어짐
- Backend와 AI 인스턴스는 각각 개별 인스턴스로 분리되어 있으며, 인증 이미지 등 정적 자원은 Cloud Storage (GCS) 를 통해 공유하고,
  데이터는 Cloud SQL과 VPC 내부 IP로 직접 연결하여 사용함
- Cloud Storage(GCS) 와 Cloud DNS는 GCP의 글로벌 리소스로, VPC 외부에서 관리되며 각각 파일 저장 및 도메인 네임 서비스 기능을 수행함
- Cloud NAT가 구성되어 있어 private-subnet 내 인스턴스들(Backend, AI)은 외부 IP 없이도 인터넷으로 아웃바운드 요청(OpenAI API 호출 등) 이 가능함

<br>

### 한계 분석

| 항목 | 문제 현상 | 원인 및 영향 |
|------|------------|---------------------------|
| 다운타임 발생 | GCE 서버 수동 재시작 시 일시적 중단 | 평균 3~5분 서비스 중단 발생 가능 |
| 복구 난이도 | 롤백 경로가 명확하지 않음 | 장애 발생 시 수동 복구에 10분 이상 소요 |
| 작업 피로도 | 반복적인 콘솔 클릭 및 명령어 수행 | 전체 구성에 30~45분 이상 소요 |
| 구성 재현성 부족 | 동일 인프라 재구성이 어려움 | 설정 공유/협업 어려움, 실수 가능성 높아짐 |
| 병렬성 부족 | 각 서버에 수동 배포 필요 | 여러 서버에 동시 배포 불가능 |
| 테스트 안정성 낮음 | 통합 QA 환경 부족 | 기능별 수동 테스트로 품질 저하 위험 |
| 자동화 미적용 | CI/CD 및 IaC 도입 미완 | 반복 작업 자동화 불가, 관리 효율 낮음 |
| 보안 및 정책 표준화 부족 | 수동 IAM/방화벽 설정 | 권한 관리 및 모니터링 체계 미흡 |

<br>

# 추가 자료 



### 배포 절차 플로우차트 (시간 순 요약)

```text
00:00 - IAM 권한 설정 및 IAP 구성
00:10 - VPC 및 서브넷 구성
00:15 - 방화벽 규칙 설정
00:20 - GCE 인스턴스 (Frontend / Backend / AI) 생성
00:27 - Cloud Router 및 Cloud NAT 구성
00:30 - Cloud SQL / Cloud Storage 구성
00:37 - Cloud DNS 설정 및 도메인 연결
```

> 총 소요 예상 시간: 약 40분 내외  

<br>

### 수작업 배포 vs 자동화 배포 비교표

| 항목 | 수작업 배포 (현재) | 자동화 배포 (향후) |
|------|---------------------|---------------------|
| 배포 시간 | 30~45분 | 5~10분 |
| 다운타임 | 발생 가능 | 최소화 (무중단 배포 가능) |
| 반복성 | 낮음 | 높음 (코드 기반 반복 가능) |
| 협업 효율 | 낮음 | 높음 (버전 관리 및 리뷰 공유) |
| 재현성 | 구성마다 수동 반복 | 동일한 환경 반복 가능 |
| 복구 | 수동 조치 필요 | 자동 롤백 또는 버전 선택 가능 |
| 보안 표준화 | IAM/방화벽 수동 구성 | 정책 기반 일괄 적용 가능 |
