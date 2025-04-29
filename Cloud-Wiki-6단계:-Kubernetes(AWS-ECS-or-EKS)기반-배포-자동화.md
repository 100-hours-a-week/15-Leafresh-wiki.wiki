# 📘 설계 설명 및 타당성 확인




<br>

---

# 🧾 EKS 리소스 명세서
## 🖼️ EKS 아키텍처 다이어그램
![leafresh-cloud-architecture-v3-eks](https://github.com/user-attachments/assets/026ead81-f606-418e-aad6-0f949673d530)


## 리소스 상세 설명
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

### 코드

<details>
  <summary> 펼치기 </summary>

## k8s
### Deployment (app: fe)
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: fe-deployment
  labels:
    app: fe
spec:
  replicas: 2
  selector:
    matchLabels:
      app: fe
  template:
    metadata:
      labels:
        app: fe
    spec:
      containers:
      - name: fe
        image: 123456789012.dkr.ecr.ap-northeast-2.amazonaws.com/fe:latest
        ports:
        - containerPort: 3000
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        readinessProbe:
          httpGet:
            path: /
            port: 3000
          initialDelaySeconds: 5
          periodSeconds: 10
        livenessProbe:
          httpGet:
            path: /
            port: 3000
          initialDelaySeconds: 10
          periodSeconds: 15
```

### HPA
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: fe-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: fe-deployment
  minReplicas: 2
  maxReplicas: 6
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
```

### Ingress
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: fe-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
    kubernetes.io/ingress.class: nginx
spec:
  rules:
  - host: fe.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: fe-service
            port:
              number: 80
```

### Service
```yaml
apiVersion: v1
kind: Service
metadata:
  name: fe-service
spec:
  selector:
    app: fe
  ports:
  - port: 80
    targetPort: 3000
  type: ClusterIP
```

---

## Helm
### Deployment
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: fe-deployment
  labels:
    app: fe
spec:
  replicas: 2
  selector:
    matchLabels:
      app: fe
  template:
    metadata:
      labels:
        app: fe
    spec:
      containers:
      - name: fe
        image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}" # values.yaml에 지정한 image repo, tag 값
        ports:
        - containerPort: 3000
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        readinessProbe:
          httpGet:
            path: /
            port: 3000
          initialDelaySeconds: 5
          periodSeconds: 10
        livenessProbe:
          httpGet:
            path: /
            port: 3000
          initialDelaySeconds: 10
          periodSeconds: 15
```

### Ingress
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: fe-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
    kubernetes.io/ingress.class: nginx
spec:
  rules:
  - host: {{ .Values.ingress.host }}              # values.yaml에 지정한 ingress host 값
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: fe-service
            port:
              number: 80
```

</details>

<br>

---

# 📦 CI/CD 및 배포 연동 구조 정리
## CI/CD 다이어그램
![leafresh-v3-architecture-cicd](https://github.com/user-attachments/assets/247443a2-ccdc-44ab-be19-882ea0f7e694)

- 설명
1. 개발자가 Github로 코드 PR 또는 Push
2. Github Actions 작동
3. CI: ECR로 컨테이너 업로드, Helm 변경
4. CD: ArgoCD가 변화 감지 후 EKS에 반영


## Helm 차트 구조 설명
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

### values.yaml 예시
```yaml
image:
  repository: 123456789012.dkr.ecr.ap-northeast-2.amazonaws.com/fe   # ECR의 주소 기재
  tag: latest                                                        # 최신 버전 지정
replicaCount: 3
ingress:
  host: [leafresh 도메인]
```

<br>

## ArgoCD 연동 중 알아두면 좋을 사항들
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

# 🎛️ 운영 및 유지보수 계획