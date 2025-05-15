# 1. Docker 도입 배경 및 필요성

## 1.1 기존 인프라 구조 요약

- 단일 GCE 인스턴스에 **프론트엔드, 백엔드, AI 서버, MySQL** 등 모든 구성 요소를 통합 배포  
- **퍼블릭 서브넷**에 위치, 모든 요소가 **외부 IP를 통해 접근 가능**  
- **빅뱅 배포 방식**을 통해 전체 서비스를 일괄 배포  

## 1.2 기존 구조의 한계점

### - 환경 충돌 및 유지보수 부담
- Node.js, Java, Python, MySQL 등 **이질적인 환경이 동일 인스턴스에서 실행**  
- 환경 간 충돌 발생 가능성, 서비스 간 의존성으로 인해 **수정 시 전체 재배포 필요**  
- **간단한 수정도 전체 서비스 중단을 초래** → 운영 안정성 저하  

### - 자원 관리 비효율 및 성능 저하
- 모든 서비스가 동일한 인스턴스 자원을 공유 → **병목 현상 및 리소스 간섭**  
- 고성능 요구 서비스(AI 서버)의 과부하로 **다른 구성 요소 성능 저하**

### - 보안 및 접근 통제 한계
- 모든 요소가 외부에 노출 → **최소 권한 원칙 적용 어려움**  
- **민감한 구성 요소 격리 및 접근 제한 미흡**


## 1.3 Docker 도입이 필요한 이유

Leafresh는 서로 다른 언어 및 환경으로 구성된 **복합 서비스 구조**.  
MVP 1차에서는 통합 배포가 빠른 개발에 유리했지만, **기능 확장과 함께 다음과 같은 요구사항이 발생함:

- **환경 분리**와 충돌 방지 필요  
- **모듈 단위 배포 및 롤백** 구조 확보  
- **리소스 사용 최적화 및 유연한 확장성**  
- **보안 강화 및 민감 서비스 격리**  
- **테스트 환경 재현 용이성 확보**

-> 이러한 요구를 충족하기 위한 해법으로 **Docker 기반 컨테이너화**를 도입하기로 결정


## 1.4 Docker 도입으로 기대되는 효과

| 항목 | 기대 효과 |
|------|------------|
| **환경 격리 및 일관성 확보** | 각 구성 요소를 컨테이너로 분리 → 충돌 방지 및 OS/런타임 독립성 유지 |
| **모듈별 배포 및 장애 격리** | 서비스 단위 배포/롤백 → 일부 오류가 전체 장애로 확산되는 문제 방지 |
| **빠른 재현성과 이식성** | 동일한 Docker 이미지로 테스트, 스테이징, 운영 환경 구성 가능 |
| **리소스 최적화 및 확장성** | 필요에 따라 개별 컨테이너만 확장 가능 → 인프라 자원 효율적 사용 |
| **보안 및 접근 통제 강화** | 컨테이너 간 네트워크 격리 → 민감 서비스의 외부 노출 최소화 |


# 2. 컨테이너화 대상 및 범위

## 2.1 빅뱅 배포시 서비스 구성 요소

Leafresh 서비스는 하나의 GCE 인스턴스에 모든 구성 요소가 통합되어 구동되는 구조.
Nginx(Reverse Proxy)를 포함하여 프론트엔드, 백엔드, AI 모델, MySQL DB까지 단일 서버에서 함께 실행되며,  
구성 요소 간 자원 간섭과 운영 복잡성, 확장성 제한 등의 문제 존재. 

| 구성 요소                   | 설명                                                                 | 기존 배포 방식                                      |
|----------------------------|----------------------------------------------------------------------|----------------------------------------------------|
| **Nginx (Reverse Proxy)**  | 프론트엔드 및 백엔드 트래픽 라우팅 및 정적 파일 서빙                | 단일 GCE 인스턴스 내에서 직접 실행                 |
| **프론트엔드 (Next.js)**   | 사용자 인터페이스 및 정적 웹 페이지 제공                            | Nginx를 통해 빌드된 정적 파일을 서빙               |
| **백엔드 (Spring Boot)**   | 사용자 인증, 챌린지 등 핵심 API 및 비즈니스 로직 처리               | Java 21 기반 Spring Boot 앱을 단일 서버 내 직접 실행 |
| **AI 모델 (FastAPI)**      | 인증 결과 분석 및 챗봇 기능 제공 (LLM 기반 인퍼런스 처리)           | 동일 인스턴스 내에서 FastAPI 서버 직접 실행        |
| **MySQL DB**               | 사용자 및 챌린지 관련 데이터 저장                                    | 동일 GCE 인스턴스 내 직접 설치 및 실행             |
| **Cloud Storage**          | 인증 이미지 및 정적 리소스 저장                                      | GCP Cloud Storage 사용 (매니지드 서비스)           |
| **Cloud Pub/Sub**          | 타임딜 및 비동기 메시지 전송                                        | GCP Cloud Pub/Sub 사용 (매니지드 서비스)           |

### 구조적 특징 요약

- 모든 핵심 구성 요소가 **단일 GCE 인스턴스 내에 통합 운영**되었음
- 자원 경쟁, 장애 전파, 서비스 확장 어려움 등 구조적 한계 존재
- 프론트/백/AI 모델 간 **환경 격리 불가능**
- 운영과 배포가 수작업 중심으로 진행되어 **자동화 및 유연성 부족**

이 구조를 기반으로, 다음 단계에서는 각 요소를 분리하여 컨테이너화하고, GCE 등 서비스 특성에 맞는 배포로 전환.

--- 

## 2.2 컨테이너화 대상 범위 및 역할 

### Frontend (Next.js)
- 정적 페이지 제공과 동시에 서버 사이드 렌더링(SSR) 처리 담당 
- 변경 주기가 잦고, 빠른 테스트와 배포가 중요한 컴포넌트
- GCE에서 컨테이너화를 통해 버전 관리, 캐시 전략 분리, 독립 배포 가능
- Managed Instance Group(MIG)을 통한 Autoscaling 및 롤링 업데이트로 안정성 확보 

### Backend (Spring Boot)
- 사용자 인증, 챌린지 생성 및 관리, AI 연동 등 핵심 비즈니스 로직 처리 
- 컨테이너화를 통해 배포 자동화, 스케일링, 장애 격리 가능 
- GCE에 직접 배포 
- Managed Instance Group(MIG) 구성으로 트래픽 급증 대응과 장애 복구를 자동화

### AI 인증 서버 (FastAPI + vLLM)
- LLM 기반 인증 인퍼런스를 담당하며 GPU를 활용
- 고비용 리소스를 안정적으로 운영하고, 모델 교체를 유연하게 처리하기 위해 컨테이너화 적용  
→ GCE(GPU 인스턴스)에서 배포

### AI 챗봇 서버 (FastAPI + AI 모델)
- 하나의 AI 모델로 챗봇 응답, 피드백, 챌린지 생성 검열 기능 수행 
- FastAPI + 모델을 하나의 컨테이너로 구성하여 단일 관리와 리소스 최적화 
→ GCE(GPU 인스턴스)에서 배포

### Qdrant (벡터 DB)
- AI 챗봇 및 추천 기능에 사용되는 벡터 기반 검색 DB 
- MVP 단계에서는 GPU 인스턴스에 챗봇 서버와 함께 배치하여 비용 절감 
- 컨테이너화하여 향후 수평 확장이 필요한 경우 쉽게 별도 인스턴스로 분리 가능 

### MySQL
- 백엔드가 사용하는 관계형 데이터베이스로, 사용자 정보 및 챌린지 기록 등 주요 비즈니스 데이터 저장  
- 로컬 개발 및 테스트 환경 일관성을 위해 컨테이너화하여 운영 
- Cloud SQL 같은 관리형 데이터베이스보다 저렴해 비용 절감 가능  

### Redis
- 인증 상태 캐싱과 타임딜 메시지 큐 등 빠른 응답이 필요한 로직에 사용 
- 빠른 응답성과 장애 발생 시 빠른 복구가 중요하기 때문에 GCE 내부 컨테이너로 배포
- 컨테이너화하여 백엔드 서버와의 내부 통신 최적화

<br>

# 3. Docker 기반 아키텍처 구성도
<img width="1146" alt="스크린샷 2025-05-15 오전 11 26 53" src="https://github.com/user-attachments/assets/84188fb3-f8d7-408d-8766-166c54a496ff" />


<br>

## 3.1 주요 구성 요소 및 역할

### 네트워크 및 리소스 배치

- **VPC**  
  - `asia-northeast3 (Seoul)` 리전에 구성
  - Zone 분산(`asia-northeast3-a`, `asia-northeast3-b`)을 통한 고가용성 확보

- **Subnet 분리**  
  - Private Subnet 내에 모든 인스턴스 배치
  - External 통신은 Load Balancer 및 Cloud NAT를 통해 처리

- **Cloud NAT**  
  - 프라이빗 인스턴스의 외부 인터넷 아웃바운드 트래픽을 지원

- **Cloud DNS**  
  - 사용자 도메인 요청을 HTTPS Load Balancer로 연결

### 인프라 오토스케일링 및 보안

- **Managed Instance Group (MIG)**  
  - Frontend(Next.js), Backend(Spring Boot) 인스턴스 자동 스케일링
  - Instance Template + Health Check를 기반으로 탄력적 운영

- **IAM & Secret Manager**  
  - 서비스 계정 별 최소 권한 원칙 적용
  - 컨테이너 구동 시 Secret Manager를 통해 민감정보 (DB 비밀번호, API 키 등) 안전하게 주입

### CI/CD 및 배포 흐름

- **개발 프로세스**  
  - 개발자가 GitHub에 소스코드 Push
  - GitHub Actions를 통한 CI/CD Pipeline 실행

- **Artifact Registry**  
  - Docker Image 빌드 및 Artifact Registry에 Push
  - 최신 이미지를 MIG 인스턴스에 배포

### 모니터링 및 알림

- **Ops Agent**  
  - 각 GCE 인스턴스에 설치하여 메트릭 및 로그 수집

- **Cloud Monitoring & Cloud Logging**  
  - 서비스 메트릭 및 에러 로그 수집 및 분석
  - Cloud Monitoring Alerting 기능을 이용해 Discord로 알림 전송

## 3.2 서비스 Tier 및 구성 요소 상세

### Frontend Tier (Next.js)

- **역할**: 사용자 인터페이스 제공, SSR(Server Side Rendering) 지원
- **환경**: GCE (MIG) 기반 배포
- **특징**:
  - Next.js 자체 서버 (`npm run start`)로 직접 서비스
  - HTTPS Load Balancer를 통해 외부 사용자 접근 지원
  - Secret Manager를 통해 외부 API Key 등 민감 정보 관리

### Backend Tier (Spring Boot)

- **역할**: 사용자 인증, 챌린지 로직, AI 서버 연동 처리
- **환경**: GCE (MIG) 기반 배포
- **특징**:
  - 내부 TCP Load Balancer를 통해 Frontend 및 AI 서버와 통신
  - 환경변수를 통해 DB(MySQL), Redis, Pub/Sub, Storage 연동
  - Secret Manager를 통한 DB/Redis 인증 정보 관리

### AI 인증 서버 (FastAPI + vLLM)

- **역할**: 챌린지 인증 결과 생성 (LLM 기반 인퍼런스)
- **환경**: GCE(GPU 인스턴스)
- **특징**:
  - 모델 가중치는 Docker 이미지에 포함하지 않고 외부에서 로딩 (볼륨 마운트 또는 GCS)
  - FastAPI + vLLM 조합으로 고속 응답 제공
  - 내부 TCP Load Balancer를 통해 Backend와 통신

### AI 챗봇 서버 (FastAPI + AI Model)

- **역할**: 챗봇 응답 생성, 챌린지 추천 검열, 피드백 처리
- **환경**: GCE(GPU 인스턴스)
- **특징**:
  - FastAPI + 하나의 통합 모델로 서비스 제공
  - Redis, Qdrant와 내부 통신
  - GPU 리소스를 효율적으로 사용

- **Qdrant (Vector DB)**
  - 역할: 챌린지 추천, 챗봇 벡터 검색 기능 제공
  - 환경: GPU 인스턴스 내 컨테이너로 배포
  - 특징: FastAPI 기반 AI 서버와 연동

### 데이터베이스 Tier

- **MySQL**
  - 역할: 사용자 및 챌린지 데이터를 저장
  - 환경: GCE 인스턴스 내부 컨테이너로 운영
  - 특징: 비용 절감을 위해 자체 관리 (Cloud SQL 미사용)

- **Redis**
  - 역할: 세션 캐시, 타임딜 메시지 큐 처리
  - 환경: GCE 인스턴스 내부 컨테이너로 운영
  - 특징: 빠른 응답성과 장애 복구를 위해 독립 구성

### 비동기 데이터 처리

- **Cloud Pub/Sub**
  - 역할: 인증 결과 및 챌린지 요청 비동기 처리
  - 특징: Backend와 AI 서버 간 비동기 메시지 전달

- **Cloud Storage**
  - 역할: 인증 이미지 파일, 로그 파일 저장
  - 특징: Backend 및 AI 서버가 연동하여 파일 업로드/다운로드


## 3.3 MVP 2차 GCP 예상 비용 정리

## 리소스별 예상 비용 (월 기준, 온디맨드 기준)

| 항목 | 단가 (월) | 수량 | 총액 | 비고 |
|------|-----------|------|-------|------|
| GCE (e2-medium) | $26.00 | 2 | $52.00 | Frontend + Backend |
| GCE (e2-medium, Redis + MySQL 컨테이너) | $26.00 | 1 | $26.00 | DB + 캐시 통합 인스턴스 |
| GCE (e2-highmem + T4 GPU, 9시간/일 × 2대) | $291.60 | 1 | $291.60 | 하루 9시간만 운영 |
| Cloud Storage (Standard) | $1.30 | 1 | $1.30 | 인증 이미지, 모델 파일 등 50GB 기준 |
| Cloud Pub/Sub | $0.40 | 1 | $0.40 | 100만 메시지 처리 가정 |
| Cloud DNS | $0.20 | 1 | $0.20 | 1개 zone |
| Artifact Registry | $0.20 | 1 | $0.20 | 2GB 이미지 저장 기준 |

<br>

## 인프라 요소 추가 비용

| 항목 | 단가 (월) | 수량 | 총액 | 비고 |
|------|-----------|------|-------|------|
| Cloud NAT | $6.00 | 1 | $6.00 | 50GB 아웃바운드 트래픽 기준 |
| HTTPS Load Balancer | $20.00 | 1 | $20.00 | 트래픽 + 인증서 + Listener 포함 |
| Cloud Logging (초과 사용) | $5.00 | 1 | $5.00 | 10GB 초과 기준 |
| Cloud Monitoring (초과 사용) | $0.05 | 1 | $0.05 | 200MB 초과 기준 |

<br>

## 총 예상 월간 비용

**$403.25 USD (개발 단계 기준, 온디맨드 + 시간제 운영 반영)**

> GPU는 하루 9시간만 사용
> AI 모델 하나는 스팟 인스턴스 사용 고려중 (Pub/Sub 사용 모델)
> AI 모델들 중 하나는 경량화가 가능하다고 해서 Cloud Run 사용 가능성 있음 

---

# 4. Docker 기반 컨테이너 서비스 구성 명세

### 1. Frontend (Next.js)

- **언어/프레임워크**: JavaScript / Next.js 13+
- **기반 이미지**: `node:18-alpine`
- **포트**: `3000`
- **컨테이너 동작 방식**:
  - `npm run build` → 정적 파일 및 서버 번들 생성
  - `npm run start` → Next.js 자체 서버로 서비스 제공
- **Docker 특징**:
  - `.dockerignore`에 `.next`, `node_modules` 포함
  - 멀티 스테이지 빌드로 용량 최적화
- 환경변수를 통해 외부 서비스 연동
  - API 서버 주소
  - 외부 서비스 키 (예: 인증 API 등)
  - Secret Manager를 통한 민감 정보 관리 
- **운영 환경**: GCE (Managed Instance Group)

### 2. Backend (Spring Boot)

- **언어/프레임워크**: Java 21 / Spring Boot 3
- **기반 이미지**: `openjdk:21-slim`
- **포트**: `8080`
- **컨테이너 동작 방식**:
  - Gradle로 JAR 빌드
  - `ENTRYPOINT ["java", "-jar", "app.jar"]`
- **Docker 특징**:
  - 환경변수를 통해 외부 서비스 연동
    - MySQL (DB 연결 정보)
    - Redis (캐시 및 메시지 큐)
    - Cloud Pub/Sub (메시지 발행/구독)
    - Cloud Storage (파일 업로드/다운로드)
- **운영 환경**: GCE (Managed Instance Group)

### 3. AI 인증 서버 (FastAPI + vLLM)

- **언어/프레임워크**: Python 3.10 / FastAPI / vLLM
- **기반 이미지**: `nvcr.io/nvidia/pytorch:23.10-py3` *(GPU 지원)*
- **포트**: `8000`
- **컨테이너 동작 방식**:
  - `uvicorn main:app --host 0.0.0.0 --port 8000`
  - vLLM 모델 로드 후 API 서빙
- **Docker 특징**:
  - 모델 가중치 미포함 (볼륨 마운트 또는 GCS에서 로딩)
  - GPU 드라이버 연동 필요 (`--gpus all`)
- **운영 환경**: GCE (GPU 인스턴스)

### 4. AI 챗봇 서버 (FastAPI + 통합 모델)

- **언어/프레임워크**: Python 3.10 / FastAPI
- **기반 이미지**: `nvcr.io/nvidia/pytorch:23.10-py3`
- **포트**: `8001`
- **컨테이너 동작 방식**:
  - 하나의 모델로 챗봇, 피드백, 검열 API 제공
  - `uvicorn app:app --port 8001`
- **Docker 특징**:
  - Qdrant와 내부 네트워크 통신 필요
  - 모델은 사전 로딩 및 Qdrant와 연동 
- **운영 환경**: GCE (GPU 인스턴스)

### 5. Qdrant (벡터 DB)

- **기반 이미지**: `qdrant/qdrant:latest`
- **포트**: `6333`
- **컨테이너 동작 방식**:
  - `/qdrant/storage` 경로에 볼륨 마운트
  - FastAPI 서버에서 HTTP API로 질의
- **Docker 특징**:
  - GCE 인스턴스에서 실행 가능
  - 내부 네트워크 기반 통신 고려
- **운영 환경**: GCE 

### 6. MySQL

- **기반 이미지**: `mysql:8.0`
- **포트**: `3306`
- **컨테이너 동작 방식**:
  - `MYSQL_ROOT_PASSWORD` 등 환경 변수 설정
  - 초기 데이터는 볼륨 또는 `init.sql` 로딩
- **Docker 특징**:
  - GCE 인스턴스 내부에서 컨테이너로 운영
- **운영 환경**: GCE


### 7. Redis

- **기반 이미지**: `redis:7.2`
- **포트**: `6379`
- **컨테이너 동작 방식**:
  - 세션 캐시, 타임딜 메시지 큐 등 처리
- **Docker 특징**:
  - 백엔드와 동일 VPC 내에서 동작
- **운영 환경**: GCE 

<br>


# 4. 기술 구성 및 배포전략

## 공통 운영 전략 (모든 서비스 공통)

### 이미지 태깅 전략

- **dev**: `서비스명:dev-브랜치명/날짜` (덮어쓰기, 최신 개발 상태 유지)
- **prod**: `서비스명:prod-버전/커밋해시` (릴리즈 단위 고정, 롤백 용이)

### 레지스트리 활용

- **Artifact Registry**(GCP) 사용
- **dev 버전**은 퍼블릭 가능 (비용 및 편의 고려)  
- **prod 버전**은 프라이빗 설정 필수 (보안 강화)
- 서비스별 **레지스트리 네임스페이스**를 분리하여 충돌 방지 및 접근 권한 분리

### 환경변수 및 비밀번호 관리

- **개발 환경**: `.env.dev`, `.env.development` 파일을 컨테이너에 mount
- **운영 환경**: `.env.production` 또는 **Secret Manager** 및 **GitHub Actions 환경변수**로 관리
- **민감 정보는 Git에 포함하지 않고, 빌드시 외부 주입**

---

## 서비스별 Dockerfile 전략

### Frontend (Next.js)

- **1단계**: 의존성 설치 및 프로젝트 빌드
- **2단계**: 빌드 결과물만 가져와 **경량화된 실행 컨테이너** 생성
  - 불필요한 개발 디펜던시 제거
  - 이미지 크기 최소화

<details>
<summary><strong>Frontend Dockerfile</strong></summary>
<div markdown="1">

```Dockerfile
# 1단계: 빌드용 이미지
FROM node:20 AS builder

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .
RUN npm run build

# 2단계: 실행용 이미지 (경량화)
FROM node:20-slim

WORKDIR /app

COPY --from=builder /app/.next ./.next
COPY --from=builder /app/public ./public
COPY --from=builder /app/package*.json ./

RUN npm install --omit=dev

ENV PORT=3000
EXPOSE 3000

CMD ["npm", "start"]
```

</div>
</details>


### Backend (Spring Boot)

- Gradle 빌드 및 **멀티 스테이지 빌드**
- 빌드 컨테이너에서 `.jar` 파일 생성 후
- 경량 JRE 기반 컨테이너에 `.jar` 파일만 복사하여 최적화

<details>
<summary><strong>Backend Dockerfile</strong></summary>
<div markdown="1">

```Dockerfile
# 1단계: 빌드용 이미지
FROM gradle:8.4-jdk21 AS builder

WORKDIR /app

COPY build.gradle settings.gradle ./
RUN gradle build -x test --stacktrace || return 0

COPY . .
RUN gradle clean build -x test

# 2단계: 실행용 이미지 (경량화)
FROM eclipse-temurin:21-jre

WORKDIR /app

COPY --from=builder /app/build/libs/*.jar app.jar

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
```

</div>
</details>


### AI 서버 (FastAPI + vLLM)

- FastAPI 서버 컨테이너화
- 모델 가중치, API 키 등은 환경변수/Secret Manager로 주입
- GPU 최적화된 베이스 이미지(FastAPI + PyTorch 기반) 사용

<details>
<summary><strong>AI Dockerfile</strong></summary>
<div markdown="1">

```Dockerfile
FROM pytorch/pytorch:2.2.0-cuda12.1-cudnn8-runtime

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

ENV MODEL_PATH=/models/vllm-model
ENV API_KEY=your_api_key_here

EXPOSE 8000

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

</div>
</details>


### Vector DB (Qdrant)

- Qdrant 공식 이미지 사용
- 내부 VPC 네트워크로만 접근 가능하도록 설정
- 향후 필요 시 스케일링을 고려한 볼륨 마운트 적용

### DB (MySQL)

- 개발/테스트: MySQL 공식 이미지 사용 + 로컬 볼륨 마운트하여 저장 (컨테이너 삭제 시 데이터 보존)
- 운영: 자체 구축한 GCE 인스턴스(MySQL 서버) 에 외부 연결, 컨테이너에는 데이터 저장하지 않음,컨테이너는 DB 서버와 네트워크를 통해 접근만 수행

### Cache (Redis)

- 개발/테스트: Redis 공식 이미지 사용 + Redis 데이터는 필요 시 로컬 볼륨 마운트하여 저장
- 운영: GCE 인스턴스 내부에 Redis 컨테이너를 띄워 운영, 별도로 관리형 Redis나 외부 서비스는 사용하지 않음

---

## 컨테이너 환경 세팅 파일

<details>
<summary><strong>docker-compose.dev.yml(개발 환경용)</strong></summary>
<div markdown="1">

```bash

version: '3.8'

services:
  frontend:
    build: ./frontend
    container_name: frontend
    ports:
      - "3000:3000"
    env_file:
      - ./frontend/.env.dev
    depends_on:
      - backend

  backend:
    build: ./backend
    container_name: backend
    ports:
      - "8080:8080"
    env_file:
      - ./backend/.env.dev
    depends_on:
      - redis
      - ai

  ai:
    build: ./ai
    container_name: ai-server
    ports:
      - "8000:8000"
    env_file:
      - ./ai/.env.dev
    depends_on:
      - vectordb

  vectordb:
    image: qdrant/qdrant
    container_name: vectordb
    ports:
      - "6333:6333"
    volumes:
      - qdrant-data:/qdrant/storage

  redis:
    image: redis:7
    container_name: redis
    ports:
      - "6379:6379"
    volumes:
      - redis-data:/data

volumes:
  redis-data:
  qdrant-data:

```
</div>
</details>

<details>
<summary><strong>docker-compose.prod.yml(운영 환경용)</strong></summary>
<div markdown="1">

```bash

version: '3.8'

services:
  frontend:
    image: gcr.io/[PROJECT_ID]/frontend:prod-latest
    container_name: frontend
    restart: always
    ports:
      - "3000:3000"
    env_file:
      - ./frontend/.env.production
    depends_on:
      - backend

  backend:
    image: gcr.io/[PROJECT_ID]/backend:prod-latest
    container_name: backend
    restart: always
    ports:
      - "8080:8080"
    env_file:
      - ./backend/.env.production
    depends_on:
      - redis
      - ai

  ai:
    image: gcr.io/[PROJECT_ID]/ai:prod-latest
    container_name: ai-server
    restart: always
    ports:
      - "8000:8000"
    env_file:
      - ./ai/.env.production
    depends_on:
      - vectordb

  vectordb:
    image: qdrant/qdrant
    container_name: vectordb
    restart: always
    ports:
      - "6333:6333"
    volumes:
      - qdrant-data:/qdrant/storage

  redis:
    image: redis:7
    container_name: redis
    restart: always
    ports:
      - "6379:6379"
    volumes:
      - redis-data:/data

volumes:
  redis-data:
  qdrant-data:

```

</div>
</details>


## 네트워크 / 데이터 / 자원 할당 전략

### 네트워크 구조

- Docker Compose의 custom bridge 네트워크를 서비스 그룹별로 생성
  - 예) `frontend-net`, `backend-net`, `ai-net`
- 컨테이너 간 통신은 **내부 DNS 이름 기반**으로 연결
  - Frontend ↔ Backend, Backend ↔ DB/Redis, Backend ↔ AI ↔ Qdrant 통신

### 데이터 볼륨 전략

- 데이터가 필요한 서비스는 **반드시 볼륨 마운트 적용**
  - 예시:
    ```yaml
    volumes:
      - db-data:/var/lib/mysql
      - qdrant-data:/qdrant/storage
    ```
- 운영환경에서는 CloudSQL 등을 통해 외부 DB 연동, 컨테이너에는 데이터 저장 X

### 자원 할당 (리소스 제한)

- Docker Compose 설정 파일에 CPU/Memory 제한 설정
- 단일 컨테이너 부하로 전체 서버 장애를 방지
- 운영환경에서는 전체 서버 리소스의 **70~80% 이내**만 사용
  - 예시:
    ```yaml
    deploy:
      resources:
        limits:
          cpus: '1.0'
          memory: 2g
    ```

---

## 5. 배포 프로세스 흐름

<img width="673" alt="스크린샷 2025-04-28 오후 8 39 23" src="https://github.com/user-attachments/assets/33967e58-e71b-47bf-b987-e52949eb1413" />

<br> 

```
[ 개발자가 GitHub 레포지토리에 Push 또는 PR 생성 ]
        ↓
[ GitHub Actions가 CI (빌드, 테스트) 수행 ]
        ↓
[ 빌드 성공 시 Docker 이미지 생성 및 Artifact Registry에 Push ]
        ↓
[ GCE 인스턴스가 Artifact Registry에서 최신 Docker 이미지 Pull ]
        ↓
[ GCE (Managed Instance Group)에서 Rolling Update로 무중단 배포 진행 ]
        ↓
[ Cloud Monitoring 헬스체크 수행 ]
        ↓
[ 정상 배포 완료 → 운영 반영 ]
```

---

## 6. 문제 발생 시 롤백 전략

| 단계 | 설명 |
|:---|:---|
| **1. 장애 탐지** | Cloud Monitoring 헬스체크 실패 또는 Discord 알림 수신 |
| **2. 트래픽 차단** | 장애 인스턴스를 즉시 분리 또는 MIG 자동조정 발생 |
| **3. 롤백 이미지 선택** | 이전 안정 버전(`prod-버전-커밋해시`) 태그 선택 |
| **4. 수동 롤백 (명령어)** | `gcloud compute instances update-container` 명령어로 안정 버전 재배포 |
| **5. 헬스체크 통과 확인** | 롤백된 버전 정상 동작 여부 모니터링 |
| **6. 후속 조치** | 장애 원인 분석 및 핫픽스 작업 진행 후 재배포 준비 |

### 롤백 명령어 예시

```bash
gcloud compute instances update-container [INSTANCE_NAME]   --container-image=gcr.io/[PROJECT_ID]/[SERVICE_NAME]:prod-버전명
```

##  CI/CD 워크플로우

<details>
<summary><strong> dev-ci.yml (Next.js 예시)</strong></summary>
<div markdown="1">

```bash 
name: CI - Dev Branch (Next.js)

on:
  push:
    branches:
      - dev

jobs:
  checkout:
    name: Checkout Source Code
    runs-on: ubuntu-latest
    outputs:
      node-version: ${{ steps.node.outputs.version }}
    steps:
      - name: Checkout repository
        uses: actions/checkout@v3

      - name: Setup Node version output (Optional)
        id: node
        run: echo "version=18" >> $GITHUB_OUTPUT  # 고정 node 버전도 가능

  install:
    name: Install Dependencies
    runs-on: ubuntu-latest
    needs: checkout
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - run: npm ci

  unit-test:
    name: Run Unit Tests
    runs-on: ubuntu-latest
    needs: install
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - run: npm ci
      - run: npm test

  docker-build:
    name: Docker Build
    runs-on: ubuntu-latest
    needs: unit-test
    steps:
      - uses: actions/checkout@v3
      - run: docker-compose build
```

</div>
</details>


<details>
<summary><strong> stage-ci.yml</strong></summary>
<div markdown="1">

```bash 
name: CI - Stage Test & Rollback

on:
  push:
    branches:
      - stage

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: 코드 체크아웃
        uses: actions/checkout@v3

      - name: Docker 이미지 빌드 및 컨테이너 실행
        run: |
          docker-compose build
          docker-compose up -d
          sleep 10

      - name: 헬스체크
        id: validate
        run: |
          echo "# validate.sh 실행"

          services=(
            "frontend:3000"
            "backend:8080"
            "ai-server:8000"
          )

          failed=()

          for service in "${services[@]}"; do
            IFS=":" read -r name port <<< "$service"
            echo "$name (포트 $port) 상태 점검 중..."
            status=$(curl -s -o /dev/null -w "%{http_code}" http://localhost:$port)

            if [ "$status" != "200" ]; then
              echo "$name 헬스체크 실패 (상태코드: $status)"
              failed+=("$name")
            else
              echo "$name 헬스체크 성공"
            fi
          done

          if [ ${#failed[@]} -ne 0 ]; then
            echo " 헬스체크 실패 서비스: ${failed[*]}"
            echo "HEALTH_CHECK_FAILED" > result.txt
            exit 1
          else
            echo " 모든 서비스가 정상 동작 중입니다!"
            exit 0
          fi

      - name: 인라인 롤백 실행
        if: ${{ failure() || steps.validate.outcome == 'failure' }}
        run: |
          echo "# 롤백 시작"

          docker-compose pull
          docker-compose up -d
          echo " 롤백 완료! 헬스체크를 다시 진행합니다..."

          # validate.sh 로직 재사용
          services=(
            "frontend:3000"
            "backend:8080"
            "ai-server:8000"
          )

          failed=()

          for service in "${services[@]}"; do
            IFS=":" read -r name port <<< "$service"
            echo "$name (포트 $port) 상태 점검 중..."
            status=$(curl -s -o /dev/null -w "%{http_code}" http://localhost:$port)

            if [ "$status" != "200" ]; then
              echo "$name 헬스체크 실패 (상태코드: $status)"
              failed+=("$name")
            else
              echo "$name 헬스체크 성공"
            fi
          done

          if [ ${#failed[@]} -ne 0 ]; then
            echo " 롤백 후에도 서비스 이상 발생: ${failed[*]}"
            echo "ROLLBACK_FAILED" > result.txt
            exit 1
          else
            echo " 롤백 후 서비스 정상 확인되었습니다!"
            exit 0
          fi

      - name: 🧹 컨테이너 종료
        if: always()
        run: docker-compose down

      - name: Discord 알림 전송
        env:
          DISCORD_WEBHOOK_URL: ${{ secrets.DISCORD_WEBHOOK_URL }}
        run: |
          message=""
          if [ -f result.txt ]; then
            result=$(cat result.txt)
            if [ "$result" == "HEALTH_CHECK_FAILED" ]; then
              message="[Stage 테스트 실패] 헬스체크 실패로 롤백이 실행되었습니다."
            elif [ "$result" == "ROLLBACK_FAILED" ]; then
              message="[롤백 실패] 롤백 후에도 문제가 있습니다. 긴급 확인 필요!"
            fi
          else
            message="[Stage 테스트 통과] 운영(main) 브랜치로 병합 가능!"
          fi

          curl -H "Content-Type: application/json" \
            -X POST \
            -d "{\"content\": \"$message\"}" \
            "$DISCORD_WEBHOOK_URL"
```

</div>
</details>


<details>
<summary><strong>prod-cd.yml</strong></summary>
<div markdown="1">

```bash 
name: Deploy to Server (Inline logic)

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Deploy via SSH with inline logic
        uses: appleboy/ssh-action@v1
        with:
          host: ${{ secrets.SSH_HOST }}
          username: ${{ secrets.SSH_USER }}
          key: ${{ secrets.SSH_KEY }}
          script: |
            # Discord Webhook (환경변수 또는 secret로 주입된 값 사용)
            DISCORD_WEBHOOK_URL="${DISCORD_WEBHOOK_URL}"

            send_discord() {
              message="$1"
              curl -H "Content-Type: application/json" \
                -X POST \
                -d "{\"content\": \"$message\"}" \
                "$DISCORD_WEBHOOK_URL"
            }

            echo "서비스 배포를 시작합니다..."
            cd /path/to/project
            git pull origin main

            docker-compose pull
            docker-compose up -d
            sleep 10

            echo "헬스체크를 시작합니다..."
            services=(
              "frontend:3000"
              "backend:8080"
              "ai-server:8000"
            )

            failed=()
            for service in "${services[@]}"; do
              IFS=":" read -r name port <<< "$service"
              echo "$name 상태 점검 중..."
              status=$(curl -s -o /dev/null -w "%{http_code}" http://localhost:$port)

              if [ "$status" != "200" ]; then
                echo "$name 실패 (상태코드: $status)"
                failed+=("$name")
              else
                echo "$name 정상 작동"
              fi
            done

            if [ ${#failed[@]} -eq 0 ]; then
              echo "배포 성공! 모든 서비스 정상"
              send_discord "[배포 완료] 모든 서비스가 정상적으로 배포되었습니다."
              exit 0
            fi

            echo "헬스체크 실패. 롤백을 진행합니다..."
            send_discord "[배포 실패] 헬스체크 실패. 롤백을 시작합니다."

            docker-compose pull
            docker-compose up -d
            sleep 10

            echo "롤백 후 헬스체크 다시 수행..."
            failed=()
            for service in "${services[@]}"; do
              IFS=":" read -r name port <<< "$service"
              echo "$name 상태 점검 중..."
              status=$(curl -s -o /dev/null -w "%{http_code}" http://localhost:$port)

              if [ "$status" != "200" ]; then
                echo "$name 여전히 실패 (상태코드: $status)"
                failed+=("$name")
              else
                echo "$name 정상 작동"
              fi
            done

            if [ ${#failed[@]} -eq 0 ]; then
              echo "롤백 성공. 서비스 정상화 완료."
              send_discord "[롤백 완료] 롤백 후 모든 서비스가 정상적으로 복구되었습니다."
              exit 0
            else
              echo "롤백 실패. 여전히 문제 발생: ${failed[*]}"
              send_discord "[롤백 실패] 롤백 후에도 문제 발생. 긴급 점검이 필요합니다. (${failed[*]})"
              exit 1
            fi
```

</div>
</details>



# Docker 도입 전후 핵심 변화

| 항목 | Docker 도입 전 | Docker 도입 후 |
|------|----------------|----------------|
| **배포 방식** | 수동 빌드 후 `SCP`로 파일 전송, `gcloud compute ssh`로 서버 접속 후 직접 실행 | Docker 이미지 빌드 후 **이미지 태그 기반 관리**, `docker run` 또는 **CI/CD 자동화 배포** |
| **환경 관리** | 모든 서비스가 하나의 OS 환경 공유 → 충돌 발생 가능성 | 각 서비스별로 **독립된 컨테이너 환경 격리** |
| **롤백 전략** | 수동으로 이전 코드 복원 및 서버에 재전송 필요 | **이전 이미지 태그로 빠른 롤백 가능** (`docker pull`, `docker run`) |
| **장애 대응** | 한 구성 요소 장애 시 전체 시스템 영향 | **장애 컨테이너만 재시작 또는 교체** 가능 |
| **확장성 및 자원 관리** | 인스턴스 단위로 확장, 리소스 과잉 할당 위험 | **컨테이너 단위 확장**, 서비스별 리소스 할당 가능 |

