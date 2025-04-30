## 🌿 목차
> 1. [전체 시스템 아키텍처](#1-전체-시스템-아키텍처)
> 2. [사용 기술 명세](#2-사용-기술-명세)
> 3. [모니터링 설계](#3-모니터링-설계)
> 4. [인프라 설계의 효과](#4-인프라-설계의-효과)

<br>
<br>

## 1. 전체 시스템 아키텍처

### 1.1. 전체 AI 아키텍처

<img width="850" alt="image" src="https://github.com/user-attachments/assets/1c14aaa8-7cbc-4e43-9a15-5de0c8b4513b" />


### 1.2. 이미지 모델 세부 아키텍처

<img width="850" alt="image" src="https://github.com/user-attachments/assets/af5d7d1b-03b8-47d7-95c4-62f9c0c3fbac" />

 - BE -> Load Balancer : 인증 요청 (POST) <br>
 - Load Balancer -> FastAPI (AI) server : 요청 분산 <br>
 - FastAPI가 요청 내용을 json.dumps()로 문자열 반환 : JSON -> String <br>
 - SQS에 JSON 문자열 저장 <br>
 - Worker가 Long Polling으로 SQS를 계속 모니터링 (max 20s) <br>
 - Message가 존재할 경우 가져옴 <br>
 - json.loads()로 복원 : String -> JSON <br>
 - S3에서 URL로 원본 이미지 파일 찾아서 다운로드 <br>
 - challengeName + image file을 vLLM 모델에 입력 <br>
 - AI (FastAPI) -> BE : 결과 전송 (POST)


### 1.3. 텍스트 모델 세부 아키텍처
<img width="850" alt="image" src="https://github.com/user-attachments/assets/e9e1ee49-817c-42ec-bac0-70dacc16a087" />

 - BE -> Load Balancer : 인증 요청 (POST) <br>
 - Load Balancer -> FastAPI (AI) server : 요청 분산 <br>
 - 컨테이너에 같이 배포한 문서를 임베딩하여 QdrantDB 서버에 저장 <br>
 - FastAPI가 요청 내용을 피드백, 검증, 카테고리 내용을 JSON형태로 Mistral 7B 모델로 전달 및 응답 출력 <br>
 - 사용자의 직접 입력 내용은 LangChain(Rrtrieval + Prompt)으로 호출 <br>
 - QdrantDB 서버에서 search top-k 방식 등 RAG기법을 통해 사용자의 입력(question) + 문서(context)내용을 모델에 전달 <br>
 - JSON 포맷으로 챌린지 리스트 생성해야 하므로 파싱 진행 및 최종 응답 출력




<br>

## 2. 사용 기술 명세

### 2.1. 인프라 (Infrastructure)

도구 | 내용
-- | --
AWS EC2 | - FastAPI 서버, Worker, vLLM 모델 호스팅 <br> - Auto Scaling Group 기반 확장성 확보
AWS SQS | - 챌린지 인증 요청 메시지 큐 관리 <br> - FastAPI 서버에서 인증 요청을 수신 후 메시지를 SQS에 저장 <br> - Worker가 Long Polling 방식으로 메시지를 대기 및 처리
AWS S3 | - 사용자로부터 수신한 인증 이미지 저장 <br> - Worker는 메시지 내 S3 URL을 통해 원본 이미지를 조회
AWS Load Balancer <br> (ALB) | - BE와 AI 서버 (FastAPI) 사이 Traffic Routing <br> - 장애 감지 및 가용 서버로 트래픽 분산
Docker | - AI 서버 내부 구성 요소 (FastAPI, LLM, Qdrant 등)를 컨테이너화하여 격리 및 이식성 확보 <br> - EC2 내에서 Docker 기반 컨테이너 실행 (AWS ECS/Fargrate를 사용하지 않고, EC2 + Docker 기반 구성)
Kubernetes <br> (EKS) | - 현재는 EC2 + Docker 기반으로 보이나, 확장성 확보와 운영 자동화를 위해 AWS EKS를 도입할 수 있음 <br> - Pod 단위 오토스케일링 및 Rolling Update 등 지원
Private VPC | - 모든 컴포넌트는 VPC 내부에서 동작하며 외부 노출이 제한된 프라이빗 네트워크 구성 <br> - Qdrant, LLM Server, FastAPI 모두 내부 접근을 기반으로 함

### 2.2. 서버 어플리케이션

도구 | 내용
-- | -- 
FastAPI | - AI 서버의 메인 API 서버 역할 <br> - BE로 부터 `/ai/image/verification` 요청 수신 <br> - 인증 요청을 수신 후 payloaad를 처리, SQS에 메시지 전송 <br> - 인증 결과를 `/api/challenges/{challengeId}/image/verification/result` 엔드포인트로 BE에 콜백 전송
Python boto3 | - AWS SQS, S3와 통신 <br> - S3 파일 찾기 및 다운로드, SQS 메시지 송신/수신/삭제 처리
Worker | - SQS를 Long Polling으로 모니터링 <br> - 수신한 메시지 (JSON 문자열)를 JSON 오브젝트로 파싱 (json.loads) <br> - S3에서 이미지 파일 다운로드 <br> - 인증 모델(vLLM)로 이미지와 챌린지 정보를 전달 <br> - 인증 결과를 FastAPI 서버를 통해 BE로 전송

### 2.3. LLM verify (vLLM) Model

도구 | 내용
-- | --
vLLM <br> (LLaVA-13B) | - 이미지-텍스트 멀티모달 모델 <br> - 입력된 S3 이미지 파일과 challengeName을 함께 입력 <br> - 챌린지 조건에 맞는 이미지 인증 결과 반환
LangChain | - vLLM 모델 응답을 파싱하거나 추가 비즈니스 로직 적용 <br> - LangChain PromptTemplate, MultipromptChain 및 Output Parser 사용 <br> - 모델 호출 체인을 통합적으로 관리 |

### 2.4. LLM ChatBot & Censor & FeedBack Model

도구 | 내용
-- | --
sLLM <br> (Mistral-7B) | - 빠른 추론 속도 및 낮은 리소스(VRAM/메모리)사용 모델 <br> - 사용자의 {catogory} 및 {question} 전달 <br> - 맞춤형 친환경 챌린지 목록 제공 <br> - 챌린지 생성 요청 전 유효성 검사 및 중복 방지 판단 <br> - 사용자의 단체 및 개인 챌린지 활동 내역으로 피드백 제공 
Qdrant (Vector DB) | - 챌린지 문서의 임베딩 벡터를 저장하고 검색 <br> - LangChain과 연결되어 Mistral 7B에 RAG 기반 문맥 제공
RAG | - 해당 문서 내용 임베딩 작업 및 고차원 벡터로 변환 후 코사인 유사도(SentenceTransformerEmbeddings)로 평가 
LangChain | - RAG 기법을 통해 문서 + 사용자 질문 조립(promptemplate) <br> - 친환경적으로 근거 있는 챌린지 추천을 하도록 파이프라인


<br>

## 3. 모니터링 설계

> Node Exporter -> Prometheus -> Grafana -> Alertmanager -> Discord로 연결하여 <br> AI 서버 전체 시스템 헬스 상태를 모니터링하고, <br> 장애 발생 시 빠른 알림을 통해 대응 가능하도록 설계하였다.

### 3.1. 모니터링 목표

- AI 서버 (FastAPI + Worker + Model) 인프라의 상태 및 GPU 사용량 실시간 감시
- 장애(다운, 오류 등) 및 비정상 상태 발생 시 빠른 알림 전파
- 시스템 메트릭 기반의 가시성 확보 및 이상 징후 사전 대응

### 3.2. 구성 요소 및 역할 (AWS)

구성 요소 | 역할
-- | -- 
Node Exporter | 각 AI 서버 인스턴스에 설치하여 GPU, 메모리, 디스크 사용량 등 OS 레벨 메트릭 수집
Prometheus | Node Exporter로부터 메트릭 데이터를 주기적으로 스크랩하여 저장 및 관리
Grafana | Prometheus에 저장된 메트릭을 시각화하여 대시보드 형태로 제공
Alertmanager | Prometheus가 탐지한 이상 상태를 수집하여 알림을 관리 및 전송
Discord | Alertmanager가 전송한 장애 알림을 수신하는 알림 채널 역할 

### 3.3. 데이터 흐름

<img width="250" alt="image" src="https://github.com/user-attachments/assets/8b7e1898-e315-49fb-bc75-d0078615998d" />


### 3.4. 세부 설계 

3.4.1. Node Exporter

- 설치 위치 : FastAPI 서버, vLLM 서버 모든 인스턴스
- 주요 수집 메트릭
     - GPU 사용률
     - 메모리 사용량
     - 디스크 사용량
     - 네트워크 트래픽
- endpoint 예시 : `http://localhost:9100/metrics`

3.4.2. Prometheus

- Scrape interval (수집 주기) : 15s
- Target 설정 : 각 Node Exporter 엔드포인트 등록
- Alert Rule 설정
     - GPU 사용률 90% 이상 지속 시 알림
     - 메모리 사용량 85% 이상 지속 시 알림
     - 디스크 사용량 90% 이상 지속 시 알림
     - FastAPI 서버 응답 지연 또는 다운 시 알림

3.4.3. Grafana

- 데이터 소스 : Prometheus
- 대시보드 구성 예시
     - 전체 서버 헬스 상태 대시보드
     - GPU / Memory / Disk Usage 그래프
     - SQS 큐 대기 메시지 수 모니터링 (Prometheus exporter 이용 가능)
     - 요청 처리 시간 (Request Latency) 모니터링

3.4.4. Alertmanager

- Prometheus Alertmanager와 연동하여 알림 전송
- Routing 설정 : 모든 경고를 Discord Webhook으로 발송
- 알림 대상
     - AI 서버 장애 발생
     - 리소스 한계 초과
     - 워커 장애 (SQS 큐 과적 대기 감지 등)

3.4.5. Discord

- Discord Webhook을 미리 발급하여 Alertmanager 설정에 등록
- 장애 발생 시 알림 메시지 포맷 예시

     <pre>
     🚨 [ALERT] FastAPI 서버 CPU 사용률 95% 초과
     서버명: ai-server-1
     발생시간: 2025-04-28 15:22:13
     조치 필요
     </pre>


<br>

## 4. 인프라 설계의 효과

> 모듈화된 인프라 구성과 오토 스케일링 적용을 통해서 트래픽 증가 상황에서도 유연하게 대응할 수 있도록 설계하였습니다. <br> 서비스 확장성과 안정성을 확보하여, 실시간 모니터링 기반으로 장애 발생 시 빠른 대응이 가능하도록 구죽하였습니다. 

<br>

