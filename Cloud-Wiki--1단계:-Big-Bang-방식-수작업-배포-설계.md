<br>

# 빅뱅 배포 도입 배경

<br>

   Leafresh MVP 1차는 챌린지 참여, 인증 이미지 업로드, AI 분석, 결과 확인까지의 전체 인프라 구성과 서비스 기능이 **하나의 흐름으로 유기적으로 연결된 구조**.

   단일 기능 단위가 아니라, **사용자 행동 흐름 전체가 끊김 없이 작동해야만** 실질적인 서비스 검증이 가능하다고 판단하였고,<br>
   이러한 구조적인 특성과 실제 배포 환경을 종합적으로 고려했을 때, 모든 기능을 한 번에 배포하는 빅뱅 방식이 가장 적절하다고 판단.  

<br>

### **1. 서비스 구성 요소 간 상호 의존성** 
- 프론트엔드, 백엔드, AI 서버, MySQL DB는 모두 하나의 GCE 인스턴스 내에서 함께 구동되지만, <br>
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
- **개발 편의성 (Cloud Shell)**: Cloud Shell을 통해 별도 환경 설정 없이 바로 배포 작업이 가능함.
<br>

### 2. 인스턴스 타입: **Ubuntu 22.04, n1-standard (4vCPU)**

#### Ubuntu 22.04 LTS
- **호환성**: 주요 개발 도구(Python, Java, Terraform, Git 등)와 완벽하게 호환되어 별도 설정 없이 바로 사용 가능함.

#### n1-standard (vCPU4, 15GB)
- **성능 안정성**: e2 계열보다 높은 컴퓨팅 성능과 일관된 자원 제공으로 서비스 안정성 확보에 유리  
- **멀티 서비스 대응**: 프론트엔드, 백엔드, AI, MySQL을 하나의 인스턴스에서 구동 가능할 정도의 리소스 여유 제공
- **확장 가능성**: 트래픽 및 연산 부하 증가 시, 수평 확장 또는 상위 머신 타입으로 손쉽게 확장 가능함.

<br>

### 3. GCP 서비스 구성

####  Cloud Storage (GCS)
- **정적 파일 저장**: 사용자 업로드 이미지나 AI 모델 파일 등 정적 자산을 안정적으로 저장할 수 있음.  
- **확장성과 비용 효율**: 용량에 따라 자동 확장되며, 사용한 만큼만 과금되어 초기 비용 부담이 적음.  
- **연동 용이성**: AI, 백엔드 등 다른 GCP 서비스에서 직접 접근 가능함.

#### Cloud Pub/Sub
- **비동기 메시징 처리**: AI 서버와 백엔드 간 메시지를 큐에 넣어 비동기적으로 처리할 수 있음.  
- **시스템 유연성 확보**: 메시지 처리 지연이나 실패 시에도 전체 서비스에 영향 없이 비동기 재처리 가능.  
- **확장성**: 다수의 publisher/subscriber 구조를 구성할 수 있어, 서비스 확장에 유리함.

#### Firewall
- **접근 제어**: 인바운드/아웃바운드 트래픽을 포트 및 IP 기준으로 제한해 보안을 강화할 수 있음.  
- **서비스 안정성 확보**: 필요한 포트만 허용해 불필요한 트래픽을 차단하고 운영 환경을 보호함.

<br>

### GCP 인프라 비용 산정 (월 기준)

| 항목             | 리소스 유형        | 세부 내용                          | 예상 비용 (USD) |
|------------------|---------------------|-------------------------------------|-----------------|
| GCE           | VM 인스턴스         | n1-standard (4vCPU)<br>AI / Backend / Frontend / MySQL 통합 인스턴스 운영                 | **$98.09**      |
| Cloud Storage       | 디스크 저장소 + 통신 | GCE 연결 디스크 + MySQL 데이터 저장 + 소량의 아웃바운드 트래픽 포함          | **$2.16**       |
| Cloud Pub/Sub       | 메시지 큐           | AI/백엔드 간 비동기 통신용 메시지 큐<br>40GB 사용 기준 (100GB 중)                 | **$40.00**      |
| Firewall      | 외부 트래픽         | 외부 사용자의 트래픽 허용에 따른 비용<br>(월 10MB * 4,500명 가정)                   | **$5.40**       |
| Cloud DNS     | 도메인 + 쿼리 처리   | 도메인 1개 유지 비용 + 월간 300만 쿼리 요청 처리 비용            | **$1.40**       |
| **총합**         |                     |                                     | **$147.05**     |


# 빅뱅 배포 아키텍처 다이어그램

<br>
<img width="936" alt="스크린샷 2025-05-01 오후 3 34 07" src="https://github.com/user-attachments/assets/d61453b2-cd6f-40da-bd98-a07865e1e9b0" />


<br>

### 인프라 구성 요약 

- **Nginx(Reverse Proxy), Frontend(Next.js), Backend(Java 21, Spring Boot), AI 모델, MySQL DB**는 모두 **하나의 GCE 인스턴스**에 통합되어 구동됨.
- 해당 인스턴스는 **단일 VPC 내 퍼블릭 서브넷**에 위치하며, **외부 IP**를 보유하여 인터넷과 직접 통신 가능함.
- **내부 구성요소 간 통신**은 동일 인스턴스 내에서 이루어지며, 별도의 네트워크 설정 없이 효율적으로 동작함.
- **Cloud DNS**를 통해 사용자는 도메인 기반으로 서비스(Frontend)에 접근 가능함.
- **Cloud Storage(GCS)**는 인증 이미지 등 정적 리소스를 저장하며, 인스턴스 내 애플리케이션에서 직접 접근하여 활용함.
- **AI 분석 요청**은 GCS에서 이미지를 불러온 후, 외부의 **Vertex AI API**를 호출하여 처리함.
- **Cloud Pub/Sub**는 AI 분석 요청과 결과 전달을 위한 **비동기 메시징 처리**에 사용됨.
- **Cloud DNS**와 **Cloud Storage**는 GCP의 **글로벌 리소스**로, 각각 도메인 네임 서비스와 파일 저장 기능을 수행함.
- **개발자 접근**은 외부 IP를 통해 직접 가능하며, **방화벽 규칙**을 통해 SSH 및 HTTP 접근 권한을 제어함.


<br>

# 수동 인프라 구축 및 환경 설정 가이드 (MVP 1차)

## 1단계. VPC 및 서브넷 구성

**위치**: VPC 네트워크 > VPC 네트워크 생성

1. VPC 이름: `leafresh-vpc`
2. 서브넷 구성 방식: **사용자 지정**
3. 서브넷 추가:
   - 이름: `leafresh-public-subnet`  
   - IP 범위: `10.0.1.0/24`
   - 리전: `asia-northeast3` (Seoul 리전)

> 모든 리소스(Frontend, Backend, AI, MySQL DB)는 하나의 퍼블릭 서브넷에 배치됨. 별도 private 서브넷은 생성하지 않음.

---

## 2단계. 방화벽 규칙 설정

**위치**: VPC 네트워크 > 방화벽 규칙

  1. **포트 22 (SSH)**  
     - 개발자 원격 접속 허용
     - 허용 IP 범위: (보안을 위해 지정된 IP로 제한)   
     - 대상 태그: `allow-ssh`  
     - 설명: GCE 인스턴스에 SSH 접속 허용 

  2. **포트 80 / 443 / 8080 (HTTP / HTTPS)**  
     - 사용자 요청 처리용 웹 트래픽 오픈
     - 허용 IP 범위: `0.0.0.0/0`  
     - 대상 태그: `allow-http`  
     - 설명: 외부 유저 접근 허용

---

## 3단계. GCE 인스턴스 생성

**위치**: Compute Engine > VM 인스턴스


- 인스턴스 이름: `leafresh-core`
- 서브넷: `leafresh-public-subnet`
- 외부 IP: **있음**
- OS: **Ubuntu 22.04 LTS**
- 머신 타입: **n1-standard-4 (vCPU 4, 15GB RAM)**
- 부팅 디스크: 30GB SSD 이상 권장
- Identity 및 API 접근: ``각 API에 엑세스 설정``

**설명**:  
하나의 GCE 인스턴스에서 다음 기능을 통합 운영:
- **Frontend**: Next.js 기반 웹 페이지 제공  
- **Backend**: Java 21 / Spring Boot 기반 비즈니스 로직 처리  
- **AI**: FastAPI 기반 이미지 분석 처리 (Vertex AI 호출 포함)  
- **MySQL DB**: 사용자, 챌린지, 인증 관련 데이터 저장

<br>

해당 인스턴스에 `gcloud compute ssh`로 접속한 후, 아래 명령어를 순서대로 실행하여  
**Frontend (Next.js), Backend (Java 21), AI (FastAPI), MySQL** 환경을 한 번에 구성.

---

### 1. 공통 패키지 업데이트

```bash
sudo apt update && sudo apt upgrade -y
```
### 2. Nginx 설치 및 기본 설정

```bash

# Nginx 설치
sudo apt install -y nginx

# Nginx 서비스 실행 및 부팅 시 자동 시작 설정
sudo systemctl enable nginx
sudo systemctl start nginx

# 방화벽 설정 (ufw 활성화, HTTP 허용, ufw 적용 확인)
sudo ufw enable
sudo ufw allow 'Nginx HTTP'
sudo ufw status

# nginx 방화벽 등록 후 상태 확인
sudo systemctl status nginx
```

### 3. 프론트엔드 환경 세팅  

```bash

# Node.js 22 설치 (NodeSource 공식 설치 스크립트)
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt install -y nodejs

# 버전 확인
node -v
npm -v
```

### 4. 백엔드 환경 세팅
```bash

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

### 5. AI 환경 세팅 

```bash

# Python 3.12 설치를 위한 의존성 설치
sudo apt install -y software-properties-common build-essential libssl-dev zlib1g-dev \
libbz2-dev libreadline-dev libsqlite3-dev curl libncursesw5-dev xz-utils tk-dev \
libxml2-dev libxmlsec1-dev libffi-dev liblzma-dev

# pyenv 설치
curl https://pyenv.run | bash

# pyenv 환경 설정
echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.bashrc
echo 'export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.bashrc
echo 'eval "$(pyenv init - bash)"' >> ~/.bashrc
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

### 6. DB 환경 구성 

```bash
# MySQL 서버 설치
sudo apt install -y mysql-server

# 서비스 시작 및 부팅 시 자동 시작 설정
sudo systemctl start mysql
sudo systemctl enable mysql

# 보안 설정 스크립트 실행 (비밀번호 설정 등)
sudo mysql_secure_installation

# MySQL 접속
sudo mysql -u root -p

```
---


## 4단계. Cloud Storage 설정

**위치**: `Storage > 버킷 만들기`

- 이름: `leafresh-images`
- 리전: `asia-northeast3`

**권한 설정**:
- AI 서버 서비스 계정에 `Storage Object Viewer` 역할 부여

**수명 주기 설정**:
- 객체 생성 후 1일 경과 
- prefix: temp/
- 작업: 삭제

---

## 5단계. Cloud Pub/Sub 구성

**위치**: `Pub/Sub > 주제(Topic)`

1. **주제 생성**
   - 이름: `ai-task-topic`  
   - 설명: AI 분석 요청을 백엔드에서 전송하는 용도

2. **구독 생성**
   - 이름: `ai-task-subscription`  
   - 연결 주제: `ai-task-topic`
   - 전송 방식: **Pull**  
   - 설명: AI 서버가 구독(Pull)하여 메시지를 수신하고 분석 처리 수행

3. **권한 설정**
   - Pub/Sub에 접근할 서비스 계정 또는 GCE 인스턴스에 Pub/Sub 권한(`Pub/Sub Subscriber`, `Publisher`) 부여
   - 위치: `IAM & Admin > 역할 부여`

> 구성 예시:  
> - Backend → `ai-task-topic`에 메시지 발행  
> - AI 서버 → `ai-task-subscription`을 통해 메시지 Pull 후 분석 수행  
> - 분석 결과는 HTTP 응답 또는 DB 저장 방식으로 처리

---

## 6단계. Cloud DNS 구성

**위치**: `Network Services > Cloud DNS`

1. 존 이름: `leafresh-dns`
2. 레코드 생성:
   - 타입: `A`
   - IP: 프론트 GCE 외부 IP
   - 이름: `www.leafresh.io` 또는 보유 도메인
---

<br>

# 수동 인프라 구축 및 환경 설정 가이드 (MVP 1차)

인프라 구성과 환경 설정이 완료되면, GCE 인스턴스(`leafresh-core`)에 접속하여  
프론트엔드, 백엔드, AI 서버를 GitHub에서 가져와 실행하는 수동 배포 작업 수행.

<br>

### 1. SSH 접속

```bash
# GCE 인스턴스에 SSH 접속
gcloud compute ssh leafresh-core --zone=asia-northeast3-a
```

<br>

### 2. MySQL 백업 

```bash
# 타임스탬프 생성 (YYYYMMDD_HHMMSS 형식)
timestamp=$(date +"%Y%m%d_%H%M%S")

# 로그 폴더 생성 (없으면 자동 생성)
mkdir -p ~/leafresh/logs
cd ~/leafresh/logs

# 현재 전체 MySQL 데이터베이스 백업 (루트 비밀번호 입력 필요)
sudo mysqldump -u root -p --all-databases > mysql_backup_$timestamp.sql
```
<br>

### 3. 프론트엔드 배포

```bash
# 프론트엔드 디렉토리로 이동
cd ~/leafresh/frontend

# 최신 코드 pull
git pull origin main

# 패키지 설치
npm install

# 앱 빌드
npm run build

# 이전 실행 중이던 프로세스 종료
pkill -f "npm start" || true

# 앱 실행 (포트 3000), 로그 저장
nohup npm start > ~/leafresh/logs/frontend_$timestamp.log 2>&1 &
```

<br>

### 4. 백엔드 배포

```bash
# 백엔드 디렉토리 이동
cd ~/leafresh/backend

# 최신 코드 pull
git pull origin main

# 프로젝트 빌드 (jar 생성)
./gradlew build

# 이전 실행 중이던 백엔드 프로세스 종료
pkill -f "java -jar" || true

# 백엔드 실행 (포트 8080), 로그 저장
nohup java -jar build/libs/*.jar > ~/leafresh/logs/backend_$timestamp.log 2>&1 &
```
<br>

### 5. AI 서버 배포 

```bash
# AI 디렉토리 이동
cd ~/leafresh/ai

# 최신 코드 pull
git pull origin main

# pyenv 가상환경 진입 (Python 3.12)
source ~/.pyenv/versions/3.12.0/bin/activate

# 기존 FastAPI 실행 프로세스 종료
pkill -f "uvicorn" || true

# AI 서버 실행 (포트 8000), 로그 저장
nohup uvicorn main:app --host 0.0.0.0 --port 8000 > ~/leafresh/logs/ai_$timestamp.log 2>&1 &
```
<br>

### 6. GCE - Cloud Storage mount
- [GCP Cloud Storage Mount - FUSE를 이용한 방법](https://cloud.google.com/storage/docs/gcsfuse-quickstart-mount-bucket?hl=ko)
- 간혹 가다 gcloud storage에 접근 권한이 없다고 나오는데, 이는 시간이 지나면서 해결된다.
  - 예상하기로는 서버 반영까지 시간이 걸리는 것 같다.
- GCE 내부에서 실행할 경우, ``gcloud init``은 제외하고 나머지 명령어를 실행한다.

<br>

### 7. Nginx 설정 및 적용
```bash
# 설정 파일 열기
sudo nano /etc/nginx/sites-available/default

# 예시 설정
location / {
    proxy_pass http://localhost:3000;
}

location /api {
    proxy_pass http://localhost:8080;
}

location /ai {
    proxy_pass http://localhost:8000;
}

# 문법 체크 및 적용
sudo nginx -t
sudo systemctl reload nginx
```
<br> 

### 8. 실행 상태 및 로그 확인

```bash
# 현재 열려 있는 포트 확인 
sudo lsof -i -P -n | grep LISTEN

# 실행 중인 프로세스 확인 (node, java, uvicorn 등)
ps aux | grep -E "node|java|uvicorn"

# 각 서비스 로그 마지막 10줄 확인
tail -n 10 ~/leafresh/logs/frontend_$timestamp.log
tail -n 10 ~/leafresh/logs/backend_$timestamp.log
tail -n 10 ~/leafresh/logs/ai_$timestamp.log
```

<br>

### 9. 최종 확인 체크리스트

| 서비스      | 주소                                      | 확인 여부 |
|-------------|-------------------------------------------|-----------|
| 프론트엔드  | http://<외부 IP>:3000                     | ☐         |
| 백엔드 API  | http://<외부 IP>:8080/api                 | ☐         |
| AI 서버 Docs| http://<외부 IP>:8000/docs                | ☐         |
| MySQL DB    | `sudo mysql -u root -p` → 정상 접속 여부  | ☐         |

<br>


# 서비스 연동 점검 체크리스트

> 수동 배포가 완료된 이후, 모든 구성 요소(Frontend, Backend, AI, DB, Cloud Pub/Sub, GCS, Vertex AI 등)가  
> 실제로 유기적으로 연결되어 작동하는지를 **기능 흐름 중심**으로 점검

---

### 1. 프론트 → 백엔드 요청 연동

| 항목                        | 확인 방법                                                  | 상태 |
|-----------------------------|-------------------------------------------------------------|------|
| 프론트 페이지 접속 가능     | http://<외부 IP>:3000 접속                                 | ☐    |
| 인증 요청 전송 가능         | 인증 버튼 클릭 등으로 API 호출 → 응답 확인                | ☐    |
| 백엔드 로그에 요청 수신 기록| `tail -f ~/leafresh/logs/backend_<timestamp>.log` 확인     | ☐    |

---

### 2. 백엔드 → Pub/Sub 메시지 발행

| 항목                          | 확인 방법                                                 | 상태 |
|-------------------------------|------------------------------------------------------------|------|
| 인증 요청 시 메시지 생성됨     | 콘솔 또는 backend 로그에 `Published to ai-task-topic` 확인 | ☐    |
| Pub/Sub 주제 메시지 수 증가   | GCP 콘솔 → Pub/Sub → ai-task-topic 메시지 수 증가 확인     | ☐    |

---

### 3. AI 서버 → Pub/Sub 구독 + 이미지 처리

| 항목                           | 확인 방법                                                   | 상태 |
|--------------------------------|--------------------------------------------------------------|------|
| 메시지 수신 확인               | `tail -f ~/leafresh/logs/ai_<timestamp>.log` 로 로그 확인    | ☐    |
| 메시지에 GCS 이미지 경로 포함 | `"gs://leafresh-images/..."` 경로 로그에 출력됨              | ☐    |
| 이미지 정상 다운로드 및 처리  | Vertex 호출 시작/성공 로그 확인                              | ☐    |

---

### 4. AI 서버 → Vertex AI API 호출

| 항목                         | 확인 방법                                                    | 상태 |
|------------------------------|---------------------------------------------------------------|------|
| Vertex API 호출 로그 확인     | AI 로그에 응답/분석 결과 또는 실패 로그 출력됨                | ☐    |
| 응답 결과 백엔드로 전달됨     | 백엔드에 결과 저장 또는 응답 완료 로그 확인                   | ☐    |
| 오류 없이 전체 흐름 완료됨    | 프론트 UI에 최종 인증 결과 표시 또는 정상 응답 수신됨         | ☐    |

---

### 5. MySQL DB 연동 확인

| 항목                         | 확인 방법                                                         | 상태 |
|------------------------------|--------------------------------------------------------------------|------|
| 백엔드에서 DB 연결 성공       | Spring 로그에 DB 연결 성공 또는 정상 동작 로그 출력됨             | ☐    |
| 인증 결과 DB에 저장됨        | `sudo mysql -u root -p` → 인증 테이블에서 INSERT 결과 확인       | ☐    |
| 데이터 정합성 확인            | 예상 결과가 저장되었는지 직접 조회 (`SELECT * FROM 인증테이블`)  | ☐    |

---

### 종합 판단 기준

- [ ] 프론트 요청 → 백엔드 도달
- [ ] 백엔드 → Pub/Sub 메시지 발행됨
- [ ] AI 서버 → 메시지 구독 + Vertex 호출 + 응답 완료
- [ ] DB → 인증 결과 정상 저장

> 위 모든 항목이 체크되면 서비스 전반의 연동은 **정상**
> 일부 항목이 실패할 경우, 수동 롤백 전략 참고

<br>

# 수동 롤백 전략 

### 1. 프론트엔드 롤백 

```bash
 # 프론트엔드 프로젝트 디렉토리로 이동
cd ~/leafresh/frontend

# 안정된 커밋 해시 변수로 선언 
export FE_COMMIT="안정된 커밋 해시 번호" 

# 이전 커밋 확인
git log

# 안정된 커밋으로 롤백
git checkout $FE_COMMIT

# 종속 패키지 설치
npm install

# 앱 빌드
npm run build

# 기존 실행 중인 프로세스 종료 (있으면 종료)
pkill -f "npm start"

# 앱 재실행 (로그 저장)
nohup npm start > ~/leafresh/logs/frontend_rollback.log 2>&1 &

```
<br>

### 2. 백엔드 롤백 

```bash
# 백엔드 프로젝트 디렉토리로 이동
cd ~/leafresh/backend

# 안정된 커밋 해시 변수로 선언 
export BE_COMMIT="안정된 커밋 해시 번호" 

# 이전 커밋 확인                       
git log

# 해당 커밋으로 코드 롤백                                     
git checkout $BE_COMMIT
             
# Spring Boot 프로젝트 빌드 (JAR 파일 생성)
./gradlew build

# 기존 실행 중이던 백엔드 앱 종료                             
pkill -f "java -jar" || true

# 앱 재실행                
nohup java -jar build/libs/*.jar > ~/leafresh/logs/backend_rollback.log 2>&1 &  

```
<br>

### 3. AI 서버 롤백

```bash
# AI 서버 디렉토리로 이동
cd ~/leafresh/ai

# 안정된 커밋 해시 변수로 선언 
export AI_COMMIT="안정된 커밋 해시 번호" 

# 이전 커밋 확인                            
git log

# 해당 커밋으로 코드 롤백                                     
git checkout $AI_COMMIT

# Python 가상환경 활성화              
source ~/.pyenv/versions/3.12.0/bin/activate

# 기존 실행 중인 FastAPI 서버 종료
pkill -f "uvicorn" || true
# 앱 재실행                  
nohup uvicorn main:app --host 0.0.0.0 --port 8000 > ~/leafresh/logs/ai_rollback.log 2>&1 &  

```
<br>

### 4. MySQL DB 롤백 

```bash
# MySQL 백업 파일이 저장된 경로로 이동
cd ~/leafresh/logs

# 최신 백업 파일 목록 확인 (날짜 순 정렬)                          
ls -lt mysql_backup_*.sql                   

# 아래 명령어에서 원하는 백업 파일 이름으로 대체
# 해당 백업 파일로 전체 DB 복원
sudo mysql -u root -p < mysql_backup_<백업날짜>.sql   
```
<br>

### 5. 버전 롤백을 위한 Git 태그 지정 

```bash
# 현재 커밋을 "안정된 상태"로 태그 지정
git tag mvp1-stable

# 원격 저장소에도 태그 푸시                        
git push origin mvp1-stable                 

# 나중에 롤백 시 태그 기준으로 롤백 가능 
git checkout mvp1-stable                    
```
<br>

### 롤백 후 점검 체크리스트

> 롤백이 완료된 후, 각 서비스가 정상적으로 복원되었는지 확인하는 용도 
> 서비스별 접근 가능 여부와 데이터 정합성 점검 

| 항목                      | 확인 방법                                                | 상태 |
|---------------------------|-----------------------------------------------------------|------|
| 프론트 작동 여부           | http://<외부 IP>:3000 접속                                | ☐    |
| 백엔드 API 응답 확인      | http://<외부 IP>:8080/api 접속 또는 Postman 테스트       | ☐    |
| AI 서버 정상 작동 확인     | http://<외부 IP>:8000/docs 접속 → Swagger 문서 출력 확인 | ☐    |
| DB 정합성 확인            | `sudo mysql -u root -p` 접속 후 SELECT 쿼리 수행          | ☐    |
| 서비스 전체 흐름 테스트   | 프론트에서 인증 요청 → AI 응답 → DB 저장까지 확인         | ☐    |
| 로그 확인 (Rollback 로그) | `tail -f ~/leafresh/logs/*_rollback.log` 로 오류 없는지 확인 | ☐    |
| Nginx 설정 정상 여부 | `sudo nginx -t` -> OK 출력 `etc/nginx/...`설정 확인 | ☐    |

---

<br>

# MVP 1차 기준 다운타임 발생 시점 및 대응 전략

Leafresh의 MVP 1차는 단일 GCE 인스턴스를 기반으로, Frontend, Backend, AI 서버, MySQL DB가 모두 하나의 환경에 통합됨 
이러한 구조에서는 다음 3가지 상황에서 **실질적인 다운타임이 발생할 수 있으며**, 각 시점별로 **적절한 대응 전략**을 수립하여 서비스 중단 시간과 사용자 불편을 최소화하고자 함

## 전체 배포 (Big Bang 방식)

### 상황: 

전체 배포는 프론트엔드, 백엔드, AI 서버를 포함한 모든 구성 요소를 동시에 새 버전으로 교체하는 작업. 
MVP 1차에서는 무중단 배포 환경이 마련되어 있지 않기 때문에, 각 서비스가 중단되고 재시작되는 과정에서 **일시적 다운타임**이 발생할 수 있음 

### 예상 시간: 
- 최대 5분

### 대응 전략:

- **서비스별 순차 배포**
  - 프론트 → 백엔드 → AI 순으로 하나씩 종료 및 재시작하여 전체 중단 시간 분산
- **실행 준비 후 종료**
  - 각 서비스의 `nohup` 명령을 사전 준비한 뒤 `pkill`하여 실행 공백 최소화
- **정적 점검 페이지 제공**
  - 프론트엔드에서 `maintenance.html`을 띄워 사용자에게 점검 중임을 안내
Leafresh MVP 1차는 단일 인스턴스 환경에서 수동 배포를 수행하기 때문에, 배포 또는 시스템 재시작 시 짧은 시간 동안 전체 서비스가 중단될 수 있음.

이에 따라 **사용자 접속률이 가장 낮은 심야 시간대**를 선택하여 다운타임으로 인한 사용자 불편을 최소화하고자 함 

- **점검 시간**: 오전 1시 00분 ~ 1시 10분  
- **최대 중단 시간**: 약 5분 이내  
- **사유**: 시스템 전체 배포 및 환경 재시작  
- **대상 기능**: 인증 요청, 챌린지 참여, 마이페이지 접근 등 전체 기능 일시 제한  

점검은 **사용자 접속률이 낮은 새벽 1시**에 진행되며,<br>
**주중 인증 마감(23:59) 이후 활동이 거의 없는 시간대**로 실제 서비스 영향도 최소화할 수 있음<br>
또한, 운영팀의 **실시간 대응이 가능한 시간**로 긴급 상황 발생 시 즉시 조치가 가능함.<br>
점검 시간은 사전에 공지하여 사용자 불편을 최소화 할 예정.


<br>

## 전체 서비스 재시작 (프로세스 단위)

### 상황 설명

코드 변경 없이도, 배포 스크립트 수행 또는 환경 재설정을 위해 서비스를 재시작해야 하는 경우가 발생함  
단일 GCE 인스턴스에서는 `pkill`로 기존 프로세스를 종료한 뒤  `nohup`으로 재실행하는 방식이기 때문에,  
각 프로세스가 완전히 종료되고 다시 열리기까지의 짧은 공백 동안 **서비스가 응답하지 않게 될 수 있음.**


### 예상 시간: 
- (단일 프로세스 기준) 10~30초

### 대응 전략

- **중단-재시작을 하나의 명령 블록으로 구성**
  - `pkill && nohup`을 연속 실행하여 재시작 간격 최소화
- **실행 후 포트 오픈 여부 즉시 확인**
  - `lsof`, `curl`, `tail -f` 등으로 상태 점검
- **전체 종료를 피하고 서비스별 개별 재시작 우선 고려**
  - 전체가 아니라 AI만, 백엔드만 재시작할 수 있도록 범위 조정
- **사전 안내 없이 재시작 시, 빠른 로그 확인과 복구 체크리스트 수행**

## MySQL DB 복원 (롤백)

### 상황 설명

서비스 운영 중 심각한 데이터 손상이나 코드 배포 문제로 인해 전체 MySQL 데이터베이스를 백업 파일로 복원해야 할 수 있음 
복원 작업은 실시간 트랜잭션을 중단시키며, 진행 중에는 전체 기능(로그인, 인증, 챌린지 참여 등)이 모두 중단됨.

### 예상 시간: 
- 최대 5~10분 

### 대응 전략

- **배포 직전 백업 필수**
  - `mysqldump` 명령어를 통해 모든 데이터베이스를 백업
  - 파일명에 타임스탬프 포함하여 복원 시점 명확히 기록
- **복원 시 사용자 접근 차단 또는 점검 공지 제공**
  - 인증/챌린지 기능 비활성화 또는 점검 페이지 제공
- **복원 자동화 스크립트 준비**
  - 복원 명령어를 빠르게 실행할 수 있도록 스크립트로 구성
- **복원 완료 후 서비스 연동 체크리스트 수행**
  - 로그인, 인증 요청, 마이페이지 조회 등 데이터 기반 기능 정상 여부 확인

---

## MVP 1차 장애 대응 시나리오 및 대응 방안 

### 시나리오 1: VM 인프라 관련 장애
- **문제**: VM 자체가 다운되거나 시스템 리소스 부족(CPU, RAM, 디스크 등)으로 전체 서비스 정지
- **대응 방안**: 비상 수동 배포 
- **단계별 설명**: 
    - 1. GCE 인스턴스에 `deploy.sh` 저장
    - 2. 실행권한 부여 `chmod +x ~/deploy.sh`
    - 3. 실행: `./deploy.sh` 

### 빠른 실행 요약

⚠️ 스크립트를 실행하기 전에 /deployments 디렉토리에 build.zip, backend.jar 등 각 서비스의 최신 파일을 업로드해 두어야 함

```bash
gcloud compute ssh leafresh-core --zone=asia-northeast3-a
chmod +x ~/deploy.sh
./deploy.sh
```

</div>
</details>

<details>
<summary><strong>deploy.sh (비상 수동 배포 스크립트)</strong></summary>
<div markdown="1">

```bash
#!/bin/bash

echo "인스턴스 내부 디렉토리 진입 및 준비 시작..."

# 1. 기존 프로세스 종료
echo "기존 프로세스 종료 중..."
pkill -f "java -jar"
pkill -f "uvicorn"
pkill -f "npm"
pkill -f "redis-server"
sudo systemctl stop mysql

# 2. 최신 파일 압축 해제 및 복사
echo "최신 파일 적용 중..."
cd ~/deployments || exit 1

# 프론트엔드 파일 압축 해제
unzip -o build.zip -d ~/frontend/

# 백엔드 JAR 파일 교체
mv -f backend.jar ~/backend/backend.jar

# AI 모델 파일 복사 예시
# mv -f ai_model.pt ~/ai/models/

# 3. 의존 서비스 실행
echo "의존 서비스(Redis, MySQL) 실행 중..."

# Redis
nohup redis-server --daemonize yes > redis.log 2>&1 &
echo "Redis 서버 시작됨"

# MySQL
sudo systemctl start mysql
echo "MySQL 서버 시작됨"

# 4. 백엔드(Spring Boot)
echo "백엔드(Spring Boot) 시작 중..."
cd ~/backend || { echo "백엔드 디렉토리 없음"; exit 1; }
nohup java -jar backend.jar > backend.log 2>&1 &
echo "백엔드 실행 완료"

# 5. AI 서버(FastAPI)
echo "AI 서버(FastAPI) 시작 중..."
cd ~/ai || { echo "AI 디렉토리 없음"; exit 1; }
nohup uvicorn ai_main:app --host 0.0.0.0 --port 8000 > ai.log 2>&1 &
echo "AI 서버 실행 완료"

# 6. 프론트엔드(Next.js)
echo "프론트엔드(Next.js) 시작 중..."
cd ~/frontend || { echo "프론트 디렉토리 없음"; exit 1; }
npm run build
nohup npm run start > frontend.log 2>&1 &
echo "프론트엔드 실행 완료"

# 7. Nginx 재시작
echo "Nginx 설정 테스트 및 재시작 중..."
sudo nginx -t && sudo systemctl reload nginx

# 8. 헬스 체크
echo "서비스 헬스체크 결과:"
curl -s http://localhost:3000 > /dev/null && echo "FE ✅" || echo "FE ❌"
curl -s http://localhost:8080/api/ping > /dev/null && echo "BE ✅" || echo "BE ❌"
curl -s http://localhost:8000/docs > /dev/null && echo "AI ✅" || echo "AI ❌"
redis-cli ping | grep -q PONG && echo "Redis ✅" || echo "Redis ❌"
mysqladmin ping -u root --password='yourpassword' | grep -q alive && echo "MySQL ✅" || echo "MySQL ❌"

# 9. 로그 확인 안내
echo "로그 확인 명령어:"
echo "tail -f redis.log"
echo "tail -f backend.log"
echo "tail -f ai.log"
echo "tail -f frontend.log"
echo "tail -f /var/log/mysql/error.log"
echo "tail -f /var/log/nginx/error.log"

echo "비상 수동 배포 완료!"

```

</div>
</details>

### 참고 사항
- SSH 접속 불가 시 → GCP 콘솔에서 수동 접속 시도


### 시나리오 2: 애플리케이션 단일 서비스 장애 
- **문제**: FE/BE/AI 중 하나만 죽었거나 정상적으로 실행되지 않음
- **증상**: API 응답 없음, 화면 일부 비정상, 이미지 분석 실패
- **대응 방안**: 프로세스를 종료한 후 수동으로 재시작

### 프론트엔드(Next.js) 서비스가 죽었거나 재시작이 필요한 경우

</div>
</details>

<details>
<summary><strong>Next.js 수동 재시작 절차</strong></summary>
<div markdown="1">

```bash

# 1. 실행 중인 프로세스 확인
ps aux | grep node

# 2. PID 확인 후 해당 프로세스를 종료
ps aux | grep node
# 예시 결과:
# ubuntu   23456  0.4  node server.js

kill -9 23456  # PID를 정확히 보고 종료

# 3. 서비스 수동 재시작
cd ~/frontend
npm run build
nohup npm run start > frontend.log 2>&1 &

# 4. 서비스 상태 확인
curl http://localhost:3000

# 5. 로그 확인
tail -f frontend.log

```
</div>
</details>

### 백엔드 Spring Boot 죽었거나 재시작이 필요한 경우

</div>
</details>

<details>
<summary><strong>Spring 수동 재시작 절차</strong></summary>
<div markdown="1">

```bash

# 1. 실행중인 프로세스 확인 
ps aux | grep java     

# 2. PID 확인 후 해당 프로세스를 종료
ps aux | grep java
# 예시 결과:
# ubuntu   12345  0.5  java -jar backend.jar

kill -9 12345   # PID를 정확히 보고 종료

# 3. 서비스 수동 재시작 
cd ~/backend
nohup java -jar backend.jar > backend.log 2>&1 &

#4. 서비스 상태 확인
curl http://localhost:8080/api/ping 

#5. 로그 확인 (오류 메시지 확인)
tail -f backend.log

```
</div>
</details>

</div>
</details>

### AI 서버(FastAPI) 서비스가 죽었거나 재시작이 필요한 경우

</div>
</details>

<details>
<summary><strong>FastAPI (uvicorn) 수동 재시작 절차</strong></summary>
<div markdown="1">

```bash

# 1. 실행 중인 프로세스 확인
ps aux | grep uvicorn

# 2. PID 확인 후 해당 프로세스를 종료
ps aux | grep uvicorn
# 예시 결과:
# ubuntu   34567  1.2  uvicorn ai_main:app --host 0.0.0.0 --port 8000

kill -9 34567  # PID를 정확히 보고 종료

# 3. 서비스 수동 재시작
cd ~/ai
nohup uvicorn ai_main:app --host 0.0.0.0 --port 8000 > ai.log 2>&1 &

# 4. 서비스 상태 확인
curl http://localhost:8000/docs

# 5. 로그 확인
tail -f ai.log

```
</div>
</details>


### 시나리오 3:  MySQL 서비스 장애
- **문제**: MySQL 프로세스가 비정상 종료되었거나 응답하지 않음
- **증상**: 로그인/세션 처리 실패
- **대응 반안**:
- **단계별 설명**: 
    - 1. GCE 인스턴스에 `mysql-recovery.sh` 저장
    - 2. 실행권한 부여 `chmod +x ~/mysql-recovery.sh
    - 3. 실행: `./mysql-recovery.sh` 

### 빠른 실행 요약
```bash
nano mysql-recovery.sh
chmod +x mysql-recovery.sh
./mysql-recovery.sh
```

<details>
<summary><strong>mysql-recovery.sh(MySQL 장애 대응용 스크립트)</strong></summary>
<div markdown="1">

```bash

#!/bin/bash

echo "MySQL 상태 점검 및 재시작 절차 시작"

# 1. MySQL 프로세스 상태 확인
if ps aux | grep -v grep | grep mysql > /dev/null; then
  echo "MySQL 프로세스가 실행 중입니다."
else
  echo "MySQL 프로세스가 실행되고 있지 않습니다. 재시작 시도..."
  sudo systemctl restart mysql
  sleep 2
  echo "MySQL 재시작 상태:"
  sudo systemctl status mysql | head -n 10
fi

# 2. 백엔드 재시작 여부 확인
read -p "백엔드(Spring Boot)를 함께 재시작할까요? (y/n): " RESTART_BE

if [[ "$RESTART_BE" == "y" || "$RESTART_BE" == "Y" ]]; then
  echo "백엔드 재시작 중..."

  # 기존 백엔드 프로세스 종료
  PID=$(ps aux | grep java | grep -v grep | awk '{print $2}')
  if [ -n "$PID" ]; then
    kill -9 $PID
    echo "기존 백엔드 프로세스 종료됨 (PID: $PID)"
  else
    echo "ℹ실행 중인 백엔드 프로세스가 없습니다."
  fi

  # 재시작
  cd ~/backend || { echo "❌ ~/backend 디렉토리 없음"; exit 1; }
  nohup java -jar backend.jar > backend.log 2>&1 &
  echo "백엔드 재시작 완료"
fi

# 3. 로그 확인 안내
echo "에러 로그 확인:"
echo "tail -f ~/backend/backend.log"

echo "MySQL 복구 스크립트 종료"

```

</div>
</details>

<br>

## 향후 운영 고려사항  

MVP 1차는 단일 인스턴스, 수동 배포 기반의 단순한 구조이므로 전체 배포, 전체 재시작, DB 복원과 같은 작업에서 **다운타임은 발생할 수밖에 없음.**

다만, 각 상황을 정확히 정의하고, 사전 점검 및 사용자 안내, 빠른 재시작과 복구 절차를 마련함으로써 **사용자 신뢰도와 서비스 안정성 확보가 가능**

향후 무중단 배포 전략(Blue/Green)으로 변결할 예정 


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