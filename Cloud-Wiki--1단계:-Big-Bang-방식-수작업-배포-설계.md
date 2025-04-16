# 수작업 배포 아키텍처 다이어그램

<img width="707" alt="스크린샷 2025-04-16 오후 5 44 33" src="https://github.com/user-attachments/assets/2c510ff8-bdf4-419f-93c5-e0631c9a99cf" />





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
