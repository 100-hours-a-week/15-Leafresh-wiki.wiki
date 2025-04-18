<br>

# 빅뱅 배포 도입 배경

<br>

   Leafresh MVP 1차는 챌린지 참여, 인증 이미지 업로드, AI 분석, 결과 확인까지의 전체 인프라 구성과 서비스 기능이 **하나의 흐름으로 유기적으로 연결된 구조**입니다.

   단일 기능 단위가 아니라, **사용자 행동 흐름 전체가 끊김 없이 작동해야만** 실질적인 서비스 검증이 가능하다고 판단하였고,<br>
   이러한 구조적인 특성과 실제 배포 환경을 종합적으로 고려했을 때, 모든 기능을 한 번에 배포하는 빅뱅 방식이 가장 적절하다고 판단했습니다.  

<br>

### **1. 서비스 구성 요소 간 상호 의존성** 
- 프론트엔드, 백엔드, AI 서버는 각각 독립된 GCE 인스턴스에서 구동되지만, <br>
  서비스 **기능 간에는 기술적으로 긴밀하게 연결**되어 있어 일부만 배포하거나 테스트할 경우 **정상적인 동작이 어려움**. 

- 예를 들어, 프론트엔드에서 사용자가 인증 이미지를 업로드 하더라도 AI 서버가 이미지 분석을 수행하지 않거나 <br>
  백엔드가 인증 결과를 저장 및 전달하지 않으면 인증이 완료되지 않거나 결과가 화면에 표시되지 않으면 **흐름이 중단된 것 처럼 느껴짐** 
 
- 이처럼 기능 간 의존도가 높고 분리 배포가 어려운 구조에서는 모든 구성 요소를 동시에 배포하는 빅뱅 방식이 더 안정적이라고 판단. 

<br>

### **2. 검증 대상은 개별 기능이 아닌 전체 사용자 흐름 전체** 
- Leafresh는 개별 기능이 작동하는 지가 아닌, <br>
  "사용자가 로그인 -> 챌린지 선택 -> 인증 이미지 제출 -> AI 분석 -> 결과 확인" 까지의 일련의 **사용자 경험 흐름이 온전히 작동하는지** 검증하는 것이 핵심.

- 예를 들어, 사용자가 인증을 완료했음에도 AI 분석 결과가 화면에 표시되지 않으면 <br> 
  각 기능은 개별적으로 동작하더라도, **전체 흐름이 이어지지 않으면** 사용자는 **서비스가 제대로 작동하지 않는다고 느낌**.

- 이처럼 기능이 각각 존재하는 것만으로는 충분하지 않고, 
  전체 흐름이 완결되어야만 실제 사용자 경험 기반의 검증과 피드백이 가능하기 때문에 빅뱅 배포가 적합하다고 판단.

<br>

### **3. 수작업 배포 환경과 낮은 배포 빈도**
- MVP 초기 단계에서 Terraform과 같은 자동화 도구 없이, **GCP 콘솔을 통한 수작업 배포 방식**으로 인프라를 구성

- 배포 주기 역시 **일 1건 이하**로 매우 낮기 때문에, 
  무중단이나 점진적 배포포다는 한 번에 전체를 배포하고 통합 테스트를 수행하는 방식이 더 현실적이고 효율적이라고 판단.

<br>

# 기술 스택 및 선정 이유

### 1. Cloud Provider: **GCP**

- **비용 효율성**: GCP는 $300의 무료 크레딧을 제공해 초기 인프라를 부담 없이 구성할 수 있음.  
- **보안 제어 (IAP)**: 외부 IP 없이도 IAP를 통해 SSH 및 HTTP 접근을 제어할 수 있어 내부망 배포에 유리함.  
- **개발 편의성 (Cloud Shell)**: Cloud Shell을 통해 별도 환경 설정 없이 바로 배포 작업이 가능함.
<br>

### 2. 인스턴스 타입: **Ubuntu 22.04, e2-small**

#### Ubuntu 22.04 LTS
- **호환성**: 주요 개발 도구(Python, Java, Terraform, Git 등)와 완벽하게 호환되어 별도 설정 없이 바로 사용 가능함.

#### e2-small (vCPU 2, RAM 2GB)
- **비용 절감**: 저렴한 비용으로 크레딧 소진을 최소화할 수 있음.  
- **충분한 성능**: 초기 개발·테스트에 필요한 리소스를 제공함.  
- **유연한 확장성**: 트래픽 증가 시 상위 머신 타입으로 손쉽게 확장 가능함.

<br>

### 3. GCP 서비스 구성

####  Cloud Storage (GCS)
- **정적 파일 저장**: 사용자 업로드 이미지나 AI 모델 파일 등 정적 자산을 안정적으로 저장할 수 있음.  
- **확장성과 비용 효율**: 용량에 따라 자동 확장되며, 사용한 만큼만 과금되어 초기 비용 부담이 적음.  
- **연동 용이성**: AI, 백엔드 등 다른 GCP 서비스에서 직접 접근 가능함.

#### Cloud SQL
- **관계형 데이터 관리**: 사용자, 인증, 챌린지 정보 등 정형 데이터를 안정적으로 저장하고 관리할 수 있음.  
- **운영 편의성**: 백업, 보안, 스케일링 기능을 기본 제공해 운영 부담이 적음.  
- **연동 최적화**: GCE 인스턴스와 같은 VPC 내에서 빠르고 안전하게 통신 가능함.

#### Cloud NAT
- **보안 강화**: 외부 IP 없이도 GCE 인스턴스에서 안전하게 인터넷 접근이 가능함.  
- **네트워크 구성 필수 요소**: apt, pip 등 외부 패키지 설치 시 필요한 통신 경로를 제공함.

#### Firewall
- **접근 제어**: 인바운드/아웃바운드 트래픽을 포트 및 IP 기준으로 제한해 보안을 강화할 수 있음.  
- **서비스 안정성 확보**: 필요한 포트만 허용해 불필요한 트래픽을 차단하고 운영 환경을 보호함.

<br>



# 빅뱅 배포 아키텍처 다이어그램

<br>
<img width="640" alt="스크린샷 2025-04-18 오후 5 21 59" src="https://github.com/user-attachments/assets/ed3be5c0-385b-43e1-9d0e-ce941c866de2" />




<br>

### 인프라 구성 요약 

- GCE 인스턴스(Frontend, Backend, AI)와 Cloud SQL은 모두 동일한 VPC 내부에 구성되어 있으며, 내부 IP를 통해 서로 통신함
- Frontend 인스턴스는 public-subnet에 위치하며 외부 IP를 갖고 있어, 일반 사용자들은 Cloud DNS를 통해 도메인 기반으로 접속할 수 있음 
- Backend와 AI 인스턴스는 private-subnet에 위치하고 외부 IP없이 생성되었으며, IAP (Identity-Aware Proxy)를 통해 보안 접속이 이루어짐
- Backend와 AI 인스턴스는 각각 개별 인스턴스로 분리되어 있으며, 인증 이미지 등 정적 자원은 Cloud Storage (GCS) 를 통해 공유하고,<br>
  데이터는 Cloud SQL과 VPC 내부 IP로 직접 연결하여 사용함
- Cloud NAT 및 Cloud Router가 함께 구성되어 있어, private-subnet 내 인스턴스들(Backend, AI)은 외부 IP 없이도 인터넷으로 아웃바운드 요청(Vertex API 호출 등)이 가능함
- Cloud Storage(GCS) 와 Cloud DNS는 GCP의 글로벌 리소스로, VPC 외부에서 관리되며 각각 파일 저장 및 도메인 네임 서비스 기능을 수행함

<br>

---

## 1단계. VPC 및 서브넷 구성

**위치**: VPC 네트워크 > VPC 네트워크 생성

1. VPC 이름: `leafresh-vpc`
2. 서브넷 구성 방식: **사용자 지정**
3. 서브넷 추가:
   - 이름: `leafresh-public-subnet`  (IP 범위: `10.0.1.0/24`)
   - 이름: `leafresh-private-subnet`  (IP 범위: `10.0.2.0/24`)
   - 리전은 반드시 `asia-northeast3`로 설정 

---

## 2단계. 방화벽 규칙 설정

**위치**: VPC 네트워크 > 방화벽 규칙

  1. **포트 22 (SSH)**  
     - IAP용 인바운드 규칙 생성  
     - 허용 IP 범위: `35.235.240.0/20`  
     - 대상 태그: `allow-iap-ssh`  
     - 설명: IAP를 통해 접속할 인스턴스용 SSH 규칙  

  2. **포트 8080 / 443 (HTTP / HTTPS)**  
     - 프론트엔드 인스턴스용 외부 트래픽 허용  
     - 허용 IP 범위: `0.0.0.0/0`  
     - 대상 태그: `allow-http-https`  
     - 설명: 외부 유저 접근 허용 (HTTP, HTTPS)

  3. **내부 통신 허용 (All traffic)**  
     - 내부 인스턴스 간 통신 허용 
     - 허용 IP 범위: `10.0.0.0/16`  
     - 대상 태그: 모든 인스턴스 `allow-internal`  
     - 설명: 백엔드, AI, DB 간 통신 등 VPC 내부 흐름 보장

---

## 3단계. Cloud Router & NAT 구성

**Cloud Router 생성**: VPC 네트워크 > Cloud Router > 만들기

- 이름: `leafresh-router`
- VPC: `leafresh-vpc`
- 리전: `asia-northeast3`

**Cloud NAT 생성**: VPC 네트워크 > NAT > 만들기

- 이름: `leafresh-nat`
- 연결: `leafresh-router`
- 서브넷: `leafresh-private-subnet`
- 사용: *외부 API (Vertex 등) 호출을 위한 출구 설정*

---

## 4단계. IAM & IAP 설정

**IAP 권한 부여**: IAM & Admin > IAM

- 역할 부여:
  - `IAP-secured Tunnel User`
  - `Compute Viewer`

**IAP 설정 켜기**: IAP > 리소스 > GCE 인스턴스

---

## 5단계. GCE 인스턴스 생성

**위치**: Compute Engine > VM 인스턴스

공통 권장 사양:
- OS: Ubuntu 22.04 LTS
- 머신타입: `e2-medium` 
- 부팅 디스크: 10GB SSD 

1. **인스턴스 이름: `leafresh-frontend`**  
   - 서브넷: `leafresh-public-subnet`  
   - 외부 IP: **있음**  
   - 설명: 사용자에게 웹페이지를 제공하는 **Next.js 기반 프론트엔드 서버**

2. **인스턴스 이름: `leafresh-backend`**  
   - 서브넷: `leafresh-private-subnet` 
   - 외부 IP: **없음**  
   - 설명: 비즈니스 로직과 데이터 처리를 담당하는 **Spring Boot 백엔드 서버**

3. **인스턴스 이름: `leafresh-AI`**  
   - 서브넷: `leafresh-private-subnet``  
   - 외부 IP: **없음**  
   - 설명: 이미지 분석 등의 AI 기능을 수행하는 **FastAPI 기반 AI 서버**

<br>

### **GCE 인스턴스 환경 세팅 가이드**

각 인스턴스에 `gcloud compute ssh`로 접속한 후, 아래 명령어를 따라 개발 환경 구성 (IAP 권한이 이미 부여되어 있으므로 `--tunnel-through-iap` 생략 가능)

<br>

### leafresh-frontend (Next.js 15 + Node.js 22)

```bash
# 패키지 업데이트
sudo apt update && sudo apt upgrade -y

# Node.js 22 설치 (NodeSource 공식 설치 스크립트)
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt install -y nodejs

# 버전 확인
node -v
npm -v
```

### leafresh-backend (Java 21)
```bash

# 패키지 업데이트
sudo apt update && sudo apt upgrade -y

# Java 21 (OpenJDK) 설치
sudo apt install -y openjdk-21-jdk

# JAVA_HOME 설정 (선택)
echo "export JAVA_HOME=$(dirname $(dirname $(readlink -f $(which javac))))" >> ~/.bashrc
echo "export PATH=$JAVA_HOME/bin:$PATH" >> ~/.bashrc
source ~/.bashrc

# 버전 확인
java -version
javac -version
```

### leafresh-AI (FAST API + Python 3.12)
```bash
# 패키지 업데이트
sudo apt -y pdate && sudo apt upgrade -y

# Python 3.12 설치를 위한 의존성 설치
sudo apt install -y software-properties-common build-essential libssl-dev zlib1g-dev \
libbz2-dev libreadline-dev libsqlite3-dev curl libncursesw5-dev xz-utils tk-dev \
libxml2-dev libxmlsec1-dev libffi-dev liblzma-dev

# pyenv 설치
curl https://pyenv.run | bash

# pyenv 환경 설정
echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.bashrc
echo 'export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.bashrc
echo 'eval "$(pyenv init --path)"' >> ~/.bashrc
echo 'eval "$(pyenv init -)"' >> ~/.bashrc
source ~/.bashrc

# Python 3.12 설치 및 설정
pyenv install 3.12.0
pyenv global 3.12.0

# pip 업그레이드 및 FastAPI 설치
pip install --upgrade pip
pip install fastapi uvicorn

# 버전 확인
python --version
pip --version
```
---

## 6단계. Cloud SQL 구성 (MySQL)

**위치**: `SQL > 인스턴스 만들기`

1. 엔진: MySQL 8
2. 이름: `leafresh-db`
3. 네트워크: `leafresh-vpc`에 private IP 설정
4. 사용: DB 사용자/비밀번호 생성, 백엔드에서 접속 가능하도록 IAM 설정 or DB 계정 연결*

---

## 7단계. Cloud Storage 설정

**위치**: `Storage > 버킷 만들기`

- 이름: `leafresh-images`
- 리전: `asia-northeast3`

**권한 설정**:
- AI 서버 서비스 계정에 `Storage Object Viewer` 역할 부여

---

## 8단계. Cloud DNS 구성

**위치**: `Network Services > Cloud DNS`

1. 존 이름: `leafresh-dns`
2. 레코드 생성:
   - 타입: `A`
   - IP: 프론트 GCE 외부 IP
   - 이름: `www.leafresh.io` 또는 보유 도메인

---

<br>


### 배포 체크리스트

|   단계 | 항목                          | 담당자   | 상태   |
|-------:|:------------------------------|:---------|:-------|
|      0 | IAM 권한 설정 완료            | Andrea, Izzy | ☐      |
|      1 | VPC/서브넷 생성 완료          | Andrea, Izzy | ☐      |
|      2 | 방화벽 설정 완료              | Andrea, Izzy | ☐      |
|      3 | GCE 인스턴스 생성 완료        | Andrea, Izzy | ☐      |
|      4 | Cloud Router 생성 및 NAT 설정 | Andrea, Izzy | ☐      |
|      5 | Cloud SQL 구성       | Andrea, Izzy | ☐      |
|      6 | Cloud Storage 구성       | Andrea, Izzy | ☐      |
|      7 | GCS 버킷 및 권한 구성         | Andrea, Izzy | ☐      |
|      8 | Cloud DNS 연결 설정           | Andrea, Izzy | ☐      |

<br>


# 빅뱅 배포 한계 분석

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