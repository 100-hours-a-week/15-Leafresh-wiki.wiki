# 📘 설계 설명 및 타당성 확인

## 1.EKS 도입 배경 및 기존 방식 (kubeadm) 한계

### EKS 도입배경 

Leafresh는 다양한 컴포넌트(Frontend, Backend, AI 서버, DB, Redis, Qdrant)를 가진 복합 서비스를 운영하며, 다음과 같은 운영 요구사항이 존재합니다:

| 운영 요구사항 | 세부 설명 |
|---------------|-----------|
| **무중단 서비스 제공 필요** | 챌린지 참여, 인증 진행 중 서비스 중단은 사용자 경험 악화로 직결됨 |
| **빠른 롤백 대응 필요** | AI 인증 로직, 챗봇 추천 등 신규 기능 배포 시 장애 발생 가능성 존재 |
| **자동 확장성 확보** | 챌린지 이벤트, 인증 시즌 등 특정 시기에 트래픽 급증 발생 |
| **복잡한 컴포넌트 통합 운영** | 다양한 언어(Next.js, Spring Boot, Python FastAPI)와 데이터 서비스 조합 필요 |
| **하이브리드 이식성 확보** | 특정 클라우드 종속 최소화를 위해 이식성 높은 동일 오케스트레이션 체계 필요 |
| **운영 자동화 및 생산성 향상** | 수동 배포, 인프라 관리 부담을 줄이고 안정성 및 운영 효율성 확보 필요|

이러한 요구사항을 충족시키기 위해,
- **서비스별 독립적 배포**,
- **Pod 단위 스케일링과 복구**,
- **GitOps 기반 CI/CD 자동화**,
- **멀티 AZ 고가용성** 등을 지원하는 **Kubernetes** 도입이 필요했습니다.

### Kubeadm 한계

| 항목 | 한계점 |
|------|--------|
| **클러스터 설치/구성 복잡성** | Control Plane/Worker Node 모두 직접 설치 및 구성 필요. 오류 발생 시 복구 어려움 |
| **업데이트/패치 부담** | kubelet, control-plane, add-on 수동 업그레이드 필요. 다운타임 발생 위험 |
| **확장성 문제** | 수요 증가 시 노드 수동 추가. Autoscaling 구성 복잡 (Cluster Autoscaler 직접 설정) |
| **고가용성 구성 한계** | etcd 복제, Control Plane 다중화 별도 구성 필요. 비용 증가 및 장애 대응 지연 위험 |
| **운영 자동화 부재** | GitOps 파이프라인 구축도 수동으로 진행해야 함. 장애 대응 시 인력 의존 심화 |
| **모니터링/알림 통합 부족** | Prometheus, Grafana, Alertmanager 모두 수동 설치/운영 필요 |
| **보안 관리 번거로움** | IAM, Secrets, 암호화 구성 별도 필요. CSP 서비스 연동 어려움 |

- kubeadm 기반은 **테스트/학습 환경**에서는 유용했지만,  
- 상시 운영되는 복잡한 마이크로서비스 + AI 서비스에는 **지속적 관리/확장에 한계**가 있다고 판단했습니다. 
- 저희 Leafresh 서비스는 고가용성, 자동화된 운영, 빠른 롤백 및 확장성을 확보하기 위해 kubeadm에서 관리형 Kubernetes(EKS)로 전환이 필요하다고 판단했습니다. 

<br>

## 2. 기존 방식(kubeadm) vs EKS 비교표

| 항목 | kubeadm 기반 (수동 클러스터) | EKS 기반 (관리형 클러스터) |
|------|-------------------------------|------------------------------|
| **구성 방식** | 직접 클러스터 구성 필요 (control plane, workder node 모두 수동 설정) | AWS에서 관리형으로 제공 (control plane 자동 관리) |
| **운영 복잡도** | 높음 – 지속적 수동 유지보수 필요 | 낮음 – 운영자 개입 최소화 가능 |
| **확장성** | 수동 노드 추가/삭제 (인프라 자동화 별도 구축 필요) | Managed Node Group + Auto-scaling 그룹 연동 가능|
| **배포 자동화** | ArgoCD + Helm 설치 필요, 수동 관리 | ArgoCD, Helm 연동 가능 +  EKS와 IAM 통합 용이 |
| **가용성** | etcd 복제 등 직접 구성 | EKS에서 Multi-AZ control plane 기본 제공|
| **모니터링/로그** | Prometheus/Grafana 직접 설치 | CloudWatch + Prometheus 연동 쉬움 |
| **클러스터 업데이트** | 수동 패치 (노드, kubelet 업그레이드 필요) | 예약된 유지관리 창 자동 적용 가능 |
| **네트워킹** | Calico 등 CNI 수동설정 | AWS VPC CNI 기본 제공 (보안/성능 유리) |
| **보안 연동** | Kubernetes 내부 RBAC/Secret 까지만 직접 설정 | AWS IAM,Secrets Manager와 쉽게 연동 가능 |
| **멀티 클러스터 운영** | 클러스터 수 증가 시 관리 복잡도 늘어남 | EKS Anywhere/ EKS Blueprints로 자동화 및 통합관리 가능 |

<br>

## 3. EKS 리소스 선택 근거

| 리소스 종류 | 적용 대상 | 선택 이유 |
|:------------|:-----------|:------------|
| **Deployment** | Next.js(Frontend), Spring Boot(Backend), FastAPI(AI 서버) | - Stateless 서비스 (상태 없는 웹/API 서버)<br>- 무중단 롤링 업데이트 지원<br>- HPA를 통한 수평적 확장 가능 |
| **Service** | 모든 컴포넌트 (내부 통신, 외부 노출) | - Pod IP 변경에도 안정적인 통신 보장<br>- LoadBalancer/ClusterIP/NodePort 형태로 유연한 트래픽 관리 |
| **HPA (Horizontal Pod Autoscaler)** | Backend(Spring Boot) | - 트래픽 변동에 따라 Pod 수를 자동 확장/축소<br>- CPU/메모리 기반 또는 커스텀 메트릭 기반 확장 가능 |
| **Ingress (ALB)** | Frontend, Backend, AI 서버 외부 공개용 | - HTTPS 인증서 관리 (Let's Encrypt, ACM)<br>- 도메인 기반 트래픽 라우팅<br>- 경로 기반 요청 분기 처리 가능 |
| **ConfigMap** | 환경변수(비민감 정보) 관리 | - 서비스 설정을 코드와 분리<br>- Config 변경만으로 Pod 재배포 없이 설정 적용 가능 |

<br>

## 4. 서비스별 배포 전략 

- EKS 환경에서는 기본적으로 Deployment 리소스를 사용하여 RollingUpdate 배포 전략이 네이티브로 적용됩니다.
- RollingUpdate는 Pod를 점진적으로 교체하면서 무중단 배포를 지원합니다.
- Leafresh는 Frontend, Backend 서비스에는 기본 RollingUpdate를 그대로 활용하고,
AI 기반 서비스는 Canary 전략을 적용하여 안정성을 높이기로 했습니다.

### 서비스별 배포 전략 및 적용 이유 

| 서비스 | 배포전략 | 적용 이유 |
|------|--------|------------|
| Frontend| RollingUpdate | Stateless, 변경 주기가 잦고, 영향도가 제한적 |
| Backend | RollingUpdate | 장애 시 빠른 수동 롤백 가능 |
| AI 인증 서버 | Canary 배포 | 대규모 모델 변경에 따른 리스크가 크기 때문에 점진적 검증 필요 |
| 챗봇 추천 서버 | Canary 배포 | 추천 로직 변경이 사용 경험에 큰 영향을 미치므로 트래픽 일부로 검증 필요 |

### 배포 전략별 적용 방식

#### RollingUpdate (Frontend / Backend)

| 항목 | 내용 | 
|------|--------|
| 방식| Deployment 기본 설정 (RollingUpdate) | 
| 설정값 예시 | maxUnavailable: 25%, maxSurge: 25% | 
| 장점 | 빠른 배포, 다운타임 없음 | 
| 롤백 | Helm rollback | 

<details>
<summary><strong>RollingUpdate 적용 YAML 예시 (Frontend)</strong></summary>
<div markdown="1">

<br>

- 기본 Kubernetes Deployment + RollingUpdate 설정


```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend-deployment
  labels:
    app: frontend
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 25%    # 최대 25%는 잠시 중단 가능
      maxSurge: 25%          # 최대 25%는 추가로 새로 띄울 수 있음
  selector:
    matchLabels:
      app: frontend
  template:
    metadata:
      labels:
        app: frontend
    spec:
      containers:
      - name: frontend
        image: frontend-image:v2
        ports:
        - containerPort: 3000
```

- 별다른 추가 컨트롤러 없이 Deployment만으로 무중단 업데이트
- 트래픽 흐름 유지하면서 새 버전 Pod로 교체

</div>
</details>


#### Canary (AI 인증/ 챗봇 추천)

| 항목 | 내용 | 
|------|--------|
| 방식| Argo Rollouts를 통한 Canary 배포| 
| 초기 트래픽 | 10% 트래픽만 새 버전에 전달 | 
| 트래픽 증분 계획 | 10% → 25% → 50% → 100% 순차 확대 | 
| 모니터링 | Prometheus + Discord 알림으로 Canary 상태 모니터링 | 
| 자동 롤백 | 에러율 상승 또는 Latency 상승 시 이전 버전으로 자동 롤백 가능 | 


<details>
<summary><strong> Canary 적용 YAML 예시 (AI 인증)</strong></summary>
<div markdown="1">

<br>

- Argo Rollouts 기반 Canary 전략

```
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: ai-server-rollout
spec:
  replicas: 2
  strategy:
    canary:
      steps:
      - setWeight: 10         # 새 버전에 10% 트래픽
      - pause: { duration: 5m } # 5분 관찰
      - setWeight: 25         # 25% 트래픽
      - pause: { duration: 5m }
      - setWeight: 50         # 50% 트래픽
      - pause: { duration: 5m }
      - setWeight: 100        # 100% 전환
  selector:
    matchLabels:
      app: ai-server
  template:
    metadata:
      labels:
        app: ai-server
    spec:
      containers:
      - name: ai-server
        image: ai-server-image:v2
        ports:
        - containerPort: 8000
```

- 초기 트래픽 10%로 새 버전 검증 시작
- 각 단계마다 5분씩 Pause해서 상태 모니터링
- 이상 없으면 100% 트래픽 전환
- 에러율 상승 시 자동 롤백 가능 (Argo Rollouts + Prometheus 연동 시)

</div>
</details>

<br>

## 5. 의사결정 기준 및 대안 비교표

| 항목 | 선택안 | 대안 | 선택 이유 |
|------|--------|------|------------|
| 클러스터 플랫폼 | **EKS** | kubeadm | 관리형 k8s를 사용해 운영 복잡도 낮춤, Multi-AZ 기반 고가용성을 기본으로 확보할 수 있음 |
| 배포 자동화 | **GitHub Actions + ArgoCD + Helm** | kubectl 직접 수동 실행 | GitOps 방식을 통해 배포 신뢰성과 일관성 확보, 운용 효율성 높아짐 |
| 배포 전략 | **Canary, Rolling** | Blue-Green  | Canary 및 RollingUpdate로 트래픽을 점진적으로 전환해 리스크 줄이면서 배포 비용 절감, GPU 기반 AI 서버에 추가 인스턴스가 필요한 Blue-Green 전략은 비용 부담으로 제외|
| 메시지 큐 | **SQS (AWS)** | Redis Pub/Sub 또는 Celery + RabbitMQ | AWS 네이티브 서비스와 연동이 자연스럽고, 관리 부담 없이 높은 가용성 및 비용 최적화 달성 |
| AI 배치 | **GPU EC2 인스턴스 + FAST API** | Kubernetes GPU 전용 노드 관리 | 초기 비용 과 운영 복잡도를 줄이고, GPU 리소스를 고정된 서버에 안정적으로 운영|
| 모니터링 | **Prometheus + Grafana + Discord 알림** | CloudWatch 단독 | 실시간 지표 수집 및 커스텀 경고 설정 가능, Discord를 통한 빠른 장애 알림 체계 구축 |



<br>

---

# EKS 리소스 명세서
## 1. EKS 아키텍처 다이어그램
![leafresh-cloud-architecture-v3-eks](https://github.com/user-attachments/assets/3fdddc86-349d-4bc5-9602-6c9edea8f170)



## 2. 리소스 상세 설명
### 비용 계산
| 서비스 이름 | 인스턴스 종류 | 월별 비용 (USD) | 설명 |
| --- | --- | --- | --- |
| Amazon RDS for MySQL | m4.large | 187.23 | MySQL용 서비스 |
| Amazon ElastiCache || 111.31 | Redis용 서비스 |
| Amazon EKS || 73.00 | EKS 클러스터 구축 비용 |
| S3 Standard || 10.53 | 사용자 데이터 및 로그 저장용 서비스 |
| Amazon EC2 | t2.micro | 10.51 | Bastion 서버용 |
| Application Load Balancer || 45.63 | EKS Node 연결용 ALB |
| Amazon EC2  | t3.micro | 11.59 | QDrant (AI용 DB서버)용 서비스 |
| Amazon CloudWatch || 45.75 | EKS, EC2 등 서비스 모니터링 |
| AWS Web Application Firewall (WAF) || 10.00 | 방화벽 설정 |
| Amazon Route 53 || 53.00 | 도메인 설정 |
| Amazon EC2 | g4dn.xlarge | 472.31 | AI 모델 서빙용 서버 |
|**합계**|  | **1,030.86** |  |

<br>

### 아키텍처 기본 구성
|Region|K8s Version|VPC 구성|네트워크 모델|보안 그룹|
|---|---|---|---|---|
|ap-northeast-2(Seoul)|v1.32|(Public: 1, Private: 3) * 2 AZs|AWS VPC CNI|EKS용 (Frontend/Backend/Infra), ALB용, Bastion용, <br>DB용, GPU EC2용, 모니터링용 (Grafana + Prometheus)|

<br>

### 네임스페이스
|Namespace|용도|
|---|---|
|DEV|개발 / 테스트용 환경|
|PROD|실제 운영용 환경|
|Monitoring|모니터링 및 로깅용 환경<br>(Prometheus, Grafana)|

<br>

### 노드 구분
|Node|용도|
|---|---|
|Frontend|프론트엔드 서버용 (Next.js)|
|Backend|백엔드 서버용 (SpringBoot)|
|Infra|Ingress Controller용 (Nginx Controller), ArgoCD|


<br>

### 워크로드 (AZ 1개용)

| 서비스명 | Deployment 이름 | Replica 수 | 사용 이미지 | CPU 요청/제한 | Memory 요청/제한 | HPA 설정 | Node 지정/제한 |
| -- | -- | -- | -- | -- | -- | -- | -- |
| frontend | fe-deploy | 3 | ghcr.io/org/nextjs:latest | 100m / 500m | 128Mi / 512Mi | O | NodeSelector: role=fe |
| backend | be-deploy | 3 | ghcr.io/org/springboot:latest | 200m / 1 | 256Mi / 1Gi | O | NodeSelector: role=be |
| argoCD | argocd- | 1 | argoproj/argocd:latest | 100m / 500m | 128Mi / 512Mi | X | - |
| nginx ingress | ingress-nginx | 1 | k8s.gcr.io/nginx-ingress | 100m / 500m | 128Mi / 512Mi | O | - |

<br>

### HPA (**추후 변동 가능)
| 대상 Deployment | minReplicas | maxReplicas | 기준 지표 | 조건 |
| -- | -- | -- | -- | -- |
| frontend | 3 | 5 | CPU | 70% |
| backend | 3 | 5 | CPU | 70% | 
| ingress-nginx | 3 | 4 | CPU | 80% |

<br>

### 네트워크 정책
- 기본적으로 **관련이 있는 Node끼리만 접근**하도록 규칙 설정
  | 출발지 → 도착지 | Ingress | Frontend | Backend | ArgoCD |
  | -- | -- | -- | -- | -- |
  | Ingress (ALB) | O | O | X | X |
  | Frontend | X | O | O | X |
  | Backend | X | X | O | X | 
  | ArgoCD | O | X | X | O |

<br>

---

# CI/CD 및 배포 연동 구조 정리
## 1. CI/CD 다이어그램
![leafresh-v3-architecture-cicd](https://github.com/user-attachments/assets/247443a2-ccdc-44ab-be19-882ea0f7e694)

- 설명
1. 개발자가 Github로 코드 PR 또는 Push
2. Github Actions 작동
3. CI: ECR로 컨테이너 업로드, Helm 변경
4. CD: ArgoCD가 변화 감지 후 EKS에 반영


## 2. Helm 차트 구조 설명
### Helm 기본 구조
```
my-app/
├── charts/                  # 하위 차트
│   └── fe/
│       ├── templates/
│       ├── values-dev.yaml
│       ├── values-prod.yaml
|        ...
├── templates/               # 템플릿 정의
│   ├── deployment.yaml
│   ├── service.yaml
│   └── ingress.yaml
├── values.yaml              # 기본 값 정의
├── Chart.yaml               # 차트 메타 정보
```

### 코드

<details>
  <summary> 펼치기 </summary>

## Helm
### Chart.yaml
```yaml
apiVersion: v2
name: fe                             # Chart 이름
description: A Helm chart for the FE deployment  # Chart 설명

type: application                    # 'application': 배포 가능한 앱 / 'library': 템플릿 재사용용
version: 0.1.0                       # Helm 릴리스 관리용 버전
appVersion: "1.0.0"                  # 배포할 실제 App 버전
```

### values.yaml
```yaml
replicaCount: 3               # 파드 복제 개수

image:
  repository: 123456789012.dkr.ecr.ap-northeast-2.amazonaws.com/fe  # ECR 주소
  tag: latest                 # 이미지 태그
  pullPolicy: IfNotPresent    # 이미지가 로컬에 없을 경우에만 pull

service:
  name: fe-service            # 생성할 서비스 이름
  type: ClusterIP             # 서비스 유형 (ClusterIP: 내부 통신용)
  port: 80                    # 서비스 포트
  targetPort: 3000            # 파드 컨테이너 포트

resources:
  requests:
    memory: "256Mi"           # 최소 메모리 요청
    cpu: "250m"               # 최소 CPU 요청
  limits:
    memory: "512Mi"           # 최대 메모리 제한
    cpu: "500m"               # 최대 CPU 제한

readinessProbe:
  path: /                     # 헬스 체크 경로
  port: 3000                  # 헬스 체크 포트
  initialDelaySeconds: 5      # 컨테이너 시작 후 첫 체크까지 지연 시간
  periodSeconds: 10           # 체크 주기

livenessProbe:
  path: /                     # 살아있는지 확인할 경로
  port: 3000                  # 포트
  initialDelaySeconds: 10     # 시작 후 첫 체크까지 지연 시간
  periodSeconds: 15           # 체크 주기

ingress:
  enabled: true               # Ingress 사용 여부
  annotations:                # Ingress 관련 어노테이션
    nginx.ingress.kubernetes.io/rewrite-target: /
    kubernetes.io/ingress.class: nginx
  hosts:
    - host: leafresh.com      # 도메인 주소
      paths:
        - path: /             # 라우팅 경로
          pathType: Prefix    # 경로 타입 (Prefix/Exact)

autoscaling:
  enabled: true               # HPA 사용 여부
  minReplicas: 2              # 최소 파드 개수
  maxReplicas: 6              # 최대 파드 개수
  targetCPUUtilizationPercentage: 70  # 평균 CPU 사용률 기준
```



### Deployment
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "fe.fullname" . }}-deployment  # Deployment 이름
  labels:
    app: fe                             # 앱 식별용 라벨
spec:
  replicas: {{ .Values.replicaCount }}  # 파드 복제 수
  selector:
    matchLabels:
      app: fe                           # 서비스 매칭 라벨
  template:
    metadata:
      labels:
        app: fe                         # 파드 적용 라벨
    spec:
      containers:
        - name: fe
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"  # 도커 이미지
          imagePullPolicy: {{ .Values.image.pullPolicy }}  # 이미지 pull 정책
          ports:
            - containerPort: {{ .Values.service.targetPort }}  # 컨테이너가 노출할 포트
          resources:
            {{- toYaml .Values.resources | nindent 12 }}  # 리소스 요청 및 제한

          # 파드가 준비되었는지 확인
          readinessProbe:
            httpGet:
              path: {{ .Values.readinessProbe.path }}
              port: {{ .Values.readinessProbe.port }}
            initialDelaySeconds: {{ .Values.readinessProbe.initialDelaySeconds }}
            periodSeconds: {{ .Values.readinessProbe.periodSeconds }}

          # 파드가 정상인지 확인
          livenessProbe:
            httpGet:
              path: {{ .Values.livenessProbe.path }}
              port: {{ .Values.livenessProbe.port }}
            initialDelaySeconds: {{ .Values.livenessProbe.initialDelaySeconds }}
            periodSeconds: {{ .Values.livenessProbe.periodSeconds }}

```

### Ingress
```yaml
{{- if .Values.ingress.enabled }}
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: fe-ingress
  annotations:
    {{- range $key, $value := .Values.ingress.annotations }}
    {{ $key }}: {{ $value | quote }}  # Ingress 관련 어노테이션
    {{- end }}
spec:
  rules:
    {{- range .Values.ingress.hosts }}
    - host: {{ .host }}               # 접근 도메인
      http:
        paths:
          {{- range .paths }}
          - path: {{ .path }}         # URL 경로
            pathType: {{ .pathType }} # 경로 타입
            backend:
              service:
                name: {{ $.Values.service.name }}  # 연결할 서비스
                port:
                  number: {{ $.Values.service.port }}  # 연결할 서비스 포트
          {{- end }}
    {{- end }}
{{- end }}
```

### Service
```yaml
apiVersion: v1
kind: Service
metadata:
  name: {{ .Values.service.name }}     # 서비스 이름
spec:
  selector:
    app: fe                            # 연결 파드 라벨
  ports:
    - port: {{ .Values.service.port }}           # 클러스터 내 노출 포트
      targetPort: {{ .Values.service.targetPort }}  # 파드 내부 포트
  type: {{ .Values.service.type }}     # 서비스 유형
```

### HPA
```yaml
{{- if .Values.autoscaling.enabled }}
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: fe-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: {{ include "fe.fullname" . }}-deployment  # 대상 Deployment
  minReplicas: {{ .Values.autoscaling.minReplicas }}  # 최소 파드 수
  maxReplicas: {{ .Values.autoscaling.maxReplicas }}  # 최대 파드 수
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: {{ .Values.autoscaling.targetCPUUtilizationPercentage }}  # 목표 CPU 사용률
{{- end }}
```

### helpers.tpl
- Helm 템플릿에서 공통 이름 정의 진행
```tpl
# Helm 템플릿에서 공통 이름 정의를 위한 helper
{{- define "fe.fullname" -}}
{{ .Release.Name }}-fe  # 릴리스 이름에 '-fe' 접미어를 붙여 전체 이름 구성
{{- end }}
```


</details>

<br>

## 3. ArgoCD 연동 중 알아두면 좋을 사항들
### syncPolicy
- `selfHeal`: 수동 변경 사항 자동 복구
- `prune`: Git에서 삭제된 리소스도 클러스터에서 제거

### Application 리소스 예시
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: fe-dev
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/my-org/[leafresh 깃허브].git
    targetRevision: dev
    path: charts/fe
    helm:
      valueFiles:
        - values-dev.yaml
  destination:
    server: https://kubernetes.default.svc
    namespace: dev
  syncPolicy:
    automated:
      selfHeal: true           # 수동 변경 사항 자동 복구
      prune: true              # Git에서 삭제된 리소스도 클러스터에서 제거
```

<br>

---

# 운영 및 유지보수 계획
## 1. 롤백 방식별 세부 전략

### Helm Rollback (긴급 복구용)

| 항목 | 내용 | 
|------|--------|
| 사용대상| Frontend, Backend (Rolling Update 적용 서비스) | 
| 트리거 조건 | 배포 직후 Pod CrashLoop, HTTP 5xx 급증 등 심각 장애 발생 시 | 
| 방법 | `helm rollback <릴리즈 이름> <버전 번호>` 명령어 사용 |
| 특징 | 즉각적인 복구 가능 (Git 수정 없이 빠르게 클러스터만 복원) | 
| 추가 조치 | Helm Rollback 후, Git 상태와 클러스터 상태를 일치시키기 위해 별도 Git Revert 작업 필요 | 

### Git Revert + ArgoCD Sync (정식 복구용)

| 항목 | 내용 | 
|------|--------|
| 사용대상| 전체 서비스 (Frontend, Backend, AI 서버들) | 
| 트리거 조건 | 긴급 복구 이후 지속적 관리 필요, 또는 경미한 이슈에 대한 정식 롤백 | 
| 방법 | GitHub 레포에서 문제 커밋을 `git revert <커밋 해시>` -> PR 승인 -> Merge 후 ArgoCD로 Sync |
| 특징 | Git 상태를 복구하여 장기적으로 관리 이력 유지 가능 | 
| 추가 조치 | Git 기준으로 복구되므로, 운영 이력 (버전 관리, 이슈 기록) 일관성 확보 가능 | 

### Argo Rollouts Canary Rollback (AI 서버)

| 항목 | 내용 | 
|------|--------|
| 사용대상| AI 인증 서버, 챗봇 추천 서버 | 
| 트리거 조건 | Canary 단계 (10%, 25%, 50% 전환 중)에서 에러율, Latency 상승 감지 시 | 
| 방법 | Argo Rollouts Controller가 자동으로 이전 Stable ReplicaSet으로 트래픽 복구 |
| 특징 | Canary 트래픽만 차단하므로 전체 서비스 영향 최소화 | 
| 추가 조치 | 롤백 후 장애 발생 원인 분석 및 Git 커밋 수정 진행 | 

<br>

## 2. 운영 절차 요약 플로우

```
[배포 진행]
     ↓
[Prometheus 모니터링]
     ↓
[문제 발생 감지]
     ↓
(분기)
 ├─ 심각 장애 발생
 │       ↓
 │   Helm rollback 즉시 실행
 │       ↓
 │   서비스 정상화 → Git revert 정리
 │
 └─ 경미한 이슈 발생
         ↓
    Git revert → ArgoCD Sync로 복구
```

<br>

## 3. 리소스 변경 시 동기화 전략 (자동 vs 수동 sync)

| 항목 | 내용 | 
|------|--------|
| Frontend, Backend | ArgoCD 자동 Sync 적용 (빠른 배포 및 일관성 유지) | 
| AI 인증 서버, 챗봇 추천 서버 (Canary 대상) |  ArgoCD 수동 Sync 적용 (수동 승인 후 Canary 단계별 트래픽 전환) | 
| Helm Chart 업데이트 | PR 리뷰 및 Merge 후 수동 Sync 원칙 (단, 변경 빈번한 리소스는 예약 Sync 옵션 검토 가능)|

<br>

## 3. Helm Chart 버전 관리 방법

| 항목 | 내용 | 
|------|--------|
| 버전 관리 방식 | Semantic Versioning(semver) 방식 사용 (ex: v1.2.3) | 
| 버전 명명 규칙 | -`Major`: 호환성 깨지는 큰 변경 <br> -`Minor`: 호환성 유지 기능 추가 <br> -`Patch`: 버그 수정 및 사소한 개선 | 
| Helm Chart 수정 시 | Chart.yaml 내 `version:` (Chart 자체 버전) 과 `appVersion:`(배포 애플리케이션 버전)을 명확히 구분하게 관리 |
| ArgoCD Rollback 대비 | Git에 Chart 버전별 Tag를 남겨, 필요시 롤백 가능하도록 관리 (ex: v1.2.2 롤백 대비 보관) | 

<br>

## 4. 모니터링/로깅 구성 

| 항목 | 내용 | 
|------|--------|
| 애플리케이션 메트릭 수집 | Prometheus (ArgoCD, EKS Cluster 등) | 
| 시각화 대시보드 | Grafana 대시보드 구성 (CPU/Memory 사용량, 트래픽, 에러율, 요청 지연시간) | 
| 로그 수집 | CloudWatch Logs를 통한 애플리케이션 및 시스템 로그 통합 수집 |
| AI 모델별 모니터링 | AI 모델 인증 응답 속도 및 HTTP 에러율 별도 수집 및 대시보드 구성 | 
| 서비스 헬스체크 | KubernetsLiveness/Readiness Probe 상태를 기반으로 헬스 모니터링 및 트래픽 제어 연동 | 

<br>

## 5. Alerting 구성 여부

| 항목 | 내용 | 
|------|--------|
| Alert Source| Prometheus AlertManager 연동 | 
| Alert 전달 경로 | Discord Webhook 알림 (장애/오류 알림용 채널 운영) | 
| 경고 기준 | - HTTP 5xx 비율 상승 <br> - 평균 Latency 상승 <br> - Pod CrashLoop 발생 시 <br> - CPU/Memory 과다 사용시 |
| 특이사항 | 심각 경고 (Critical) 발생 시 자동 Discord 알림 + 수동 핸들링 매뉴얼 연계 | 
