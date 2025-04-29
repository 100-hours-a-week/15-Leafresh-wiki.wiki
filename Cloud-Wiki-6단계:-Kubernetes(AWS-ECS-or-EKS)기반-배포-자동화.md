# 📘 설계 설명 및 타당성 확인




<br>

---

# 🧾 EKS 리소스 명세서
## 🖼️ EKS 아키텍처 다이어그램
![leafresh-cloud-architecture-v3-eks](https://github.com/user-attachments/assets/48e65a39-f15e-4b9a-a73c-9a5274331421)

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

### Deployment (AZ 1개용)

| 서비스명 | Deployment 이름 | Replica 수 | 사용 이미지 | CPU 요청/제한 | Memory 요청/제한 | HPA 설정 | Node 지정/제한 |
| -- | -- | -- | -- | -- | -- | -- | -- |
| frontend | frontend | 3 | ghcr.io/org/nextjs:latest | 100m / 500m | 128Mi / 512Mi | O | NodeSelector: role=fe |
| backend | backend | 3 | ghcr.io/org/springboot:latest | 200m / 1 | 256Mi / 1Gi | O | NodeSelector: role=be |
| argoCD | argoCD | 1 | argoproj/argocd:latest | 100m / 500m | 128Mi / 512Mi | X | - |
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
  | Ingress (ALB) | ✅ | ✅ | ❌ | ❌ |
  | Frontend | ❌ | ✅ | ✅ | ❌ |
  | Backend | ❌ | ❌ | ✅ | ❌ | 
  | ArgoCD | ✅ | ❌ | ❌ | ✅ |


<br>

---

# ⏫ CI/CD 및 배포 구조



<br>

---

# 🎛️ 운영 및 유지보수 계획