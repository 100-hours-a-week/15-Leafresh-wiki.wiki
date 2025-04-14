# 수작업 배포 아키텍처 다이어그램:

<img width="779" alt="스크린샷 2025-04-14 오후 3 53 43" src="https://github.com/user-attachments/assets/14138344-96ff-4205-bf19-2b628b5009bd" />

# 배포 절차 설명서: 
### 단계별 인프라 구성 절차 (GCP 콘솔)

** 아키텍처 설계 및 콘솔 구성: Izzy Lee**  
** 유지 보수 및 운영 지원: Andrea Jeon**


### 0단계: IAM 계정 추가 및 권한 부여, IAP 설정

- **작업 내용:**

  1. IAM 계정 추가 및 권한 부여
  2. IAP 설정하기
  3. IAM 계정에 IAP 권한 부여 

- **소요 시간:** 약 10분


### 1단계: VPC 및 서브넷 구성

- **작업 내용:**
  1. VPC 생성
  2. 서브넷 생성
  3. 리전: asia-northeast3 (Seoul), CIDR 대역 설정

- **소요 시간:** 약 5분


###  2단계: 방화벽 규칙 설정

- **작업 내용:**
  1. 필요한 포트 (SSH, HTTP)에 대해 IAP 접근 허용
  2. 외부 퍼블릭 IP 접근 차단


###  3단계: GCE 인스턴스 생성 (Backend & AI)

- **작업 내용:**

  1. 콘솔에서 GCE 인스턴스 2개 생성 (backend-instance, ai-instance)
  2. VPC 내부 서브넷 연결, 외부 IP 없음 설정

- **소요 시간:** 약 5분


###  4단계: Cloud SQL 인스턴스 생성 

- **작업 내용:**

  1. MySQL 인스턴스 생성 
  2. 비공개 IP로 VPC 연결

- **소요 시간:** 약 5분


###  5단계: Cloud Storage 버킷 구성

- **작업 내용:**

  1. 인증 이미지 저장용 GCS 버킷 생성(leafresh-auth-img)
  2. 권한은 Backend, AI GCE에 부여 (IAM 역할 추가) 


###  6단계: Firebase Hosting 배포 설정

- **작업 내용:**

  1. firebase init hosting으로 초기화 
  2. 빌드 결과물 지정(build/)
  3. firebase deploy 실행 


###  7단계: Cloud DNS 도메인 연결

- **작업 내용:**

  1. Cloud DNS에서 A레코드 추가
  2. Firebase Hosting IP 주소와 연결

### ✅ 배포 체크리스트

| 단계 | 항목 | 담당자 | 상태 |
|------|------|--------|------|
| 0 | IAM 권한 설정 완료 | Izzy Lee | ☐ |
| 1 | VPC/서브넷 생성 완료 | Izzy Lee | ☐ |
| 2 | 방화벽 설정 완료 | Izzy Lee | ☐ |
| 3 | GCE 인스턴스 생성 완료 | Izzy Lee | ☐ |
| 4 | Cloud SQL 인스턴스 구성 | Izzy Lee | ☐ |
| 5 | GCS 버킷 및 권한 구성 |  | ☐ |
| 6 | Firebase 초기화 및 배포 |  | ☐ |
| 7 | Cloud DNS 연결 설정 |  | ☐ |

## 도입 배경 및 한계 분석:


# 추가 자료(선택): 

