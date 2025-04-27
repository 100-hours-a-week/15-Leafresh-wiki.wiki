# 📖 kubeadm 도입 이유
## Docker 운영에서의 한계
**1. 확장성의 부족**
- 한 대의 서버에서만 컨테이너를 운영하여, CPU와 RAM 등 자원 할당의 한계가 있음.

**2. 빅뱅 배포와 다를 것 없는 다운 시 문제점**
- 서버에서 장애 발생 시 전체 서비스가 중단되어, 다운타임이 발생해 해당 시간동안 사용자의 서비스 사용이 어려움.

**3. 운영 반자동화(?)**
- CI/CD와 컨테이너화를 적용해 빅뱅 배포에서의 수동 배포 방식을 일부 벗어나긴 했으나, 컨테이너를 직접 올려야 한다는 것에서 완벽한 자동화라고 칭하기 어려움. 

<br>

## Kubeadm 도입 시 관점별 장점 및 단점
### 평가자 관점
**1. 최소 클러스터 작동**
- "Kubeadm은 실행 가능한 최소 클러스터를 시작하고 실행하는 데 필요한 작업을 수행하는 도구"라고 [공식 문서](https://kubernetes.io/ko/docs/reference/setup-tools/kubeadm/)에서 정의함.   
&rarr; Docker에서 감당하기 어려웠던 트래픽을 Kubeadm에서는 노드 단위로 분산 처리가 가능함. 

**2. 고가용성 확보**
- Kubeadm은 컨트롤 플레인 노드 1개와 이중화된 워커 노드 2개를 기본으로 실행.   
  &rarr; 서버 장애가 발생하더라도 정상적으로 서비스를 지속할 수 있음.    
- 서버 장애로 파드가 다운되어도 self-healing 기능이 자동적으로 활성화되어 복구 가능함. 

**3. 파드 단위 관리**
- K8s의 기본 단위는 파드    
&rarr; 파드 단위로 배포 및 모니터링, 상태 확인 가능    
&rarr; 실시간으로 운영자 관점에서 수정 가능


### 실무자 관점
**1. 원하는 기능만 적용 가능**
- K8s 기본 구조를 유지하면서, 클러스터 버전과 로그 정책 등 다양한 요소를 직접 관리 가능함.   
&rarr; kubeadm을 가볍게 유지하면서 서비스 제공 가능

**2. 정밀한 네트워크 설계**
- 직접 원하는 CNI (Container Network Interface)를 이용해 구성 가능 (**Calico**, Flannel 등).
- 네트워크 정책을 직접적으로 컨트롤 가능.   
e.x) `sudo kubeadm init --pod-network-cidr=[직접 CIDR 입력 가능]`

**3. CI/CD 연동성 높음**
- 팀에서 적용한 Github Actions와의 연동성이 높아 작업 환경 구성 용이.

**4. 노드별 리소스 제어**
- 보안 인증, 감사 로그 확인 등 다양한 리소스를 노드 별로 제어 가능함.


### 단점
**1. AWS ECS, EKS 대비 초기 설정의 복잡도 높음**
- EKS 등 AWS에서 완전관리 해주는 것보다, 직접 기능을 적용해야 하는 복잡도가 상대적으로 높음.

**2. 인프라 지식 필요**
- 네트워크, 인증, 보안, 리눅스 기본 설정 등 다양한 지식이 필요함.

**3. 기능별 커스터마이징 부담 가능**
- 1번에서의 내용과 동일하게, 직접 기능을 적용해야 하다 보니 이에 부담을 가질 수 있음.

<br>

---

# 🖼️ Kubeadm 클러스터 아키텍처
![andrea jeon(전찬호)-leafresh-kubeadm](https://github.com/user-attachments/assets/518473aa-9708-4ebf-aec3-3707f109a610)


<br>

---


# 📄 오케스트레이션 설계 설명
## 클러스터 구성 사항
  | 항목 | 결정 내용 | 근거 |
  | -- | -- | --|
  | 노드 수 | 1 Master, 4 Worker | - 테스트/운영 환경 기준 수평 확장 고려 |
  | 노드 역할 | Master: 컨트롤 노드 <br>Worker: 실질적인 서비스 배포 노드 | - 안정적으로 운영 가능한 아키텍처 적용 |
  | 노드 통신 | 외부와 통신: `ClusterIP + Ingress` <br> 내부에서 통신: `ClusterIP + Internal DNS` | - 외부: 도메인 기반 라우팅 가능 <br>- 내부: 서비스 간 내부 호출 |
  | 서비스 별 리플리카 수 | FE: 2, BE: 3, AI: 2, GPU: 2 | - 트래픽 부하 대비 다중 Pod 생성, 장애 시 이중화 고려 |

<br>

## CNI 네트워크 선택: Calico
- Calico vs. Flannel

  | 항목                     | Calico                                                  | Flannel                                   |
  |--------------------------|----------------------------------------------------------|--------------------------------------------|
  | **네트워크 방식**        | 레이어 3 (L3) 기반 라우팅 | VXLAN 등 오버레이 네트워크 사용 |
  | **설정 난이도**          | 난이도 있음 (보안 정책 등 고급 설정 지원) | 빠른 설치 및 배포 가능 |
  | **성능**                 | 우수 (낮은 지연, 높은 처리량) | 중간 |
  | **네트워크 정책 지원**   | Kubernetes NetworkPolicy 지원 | 미지원 |
  | **확장성 및 유연성**     | 매우 우수 | 제한적 |


- 왜 Calico를 선택했는가?
  1. 네트워크 정책 명확한 설정 가능 &rarr; AI 노드는 BE 노드와만 통신할 수 있도록 설정 가능
  2. 워크로드 기반 접근 제어 가능 &rarr; 보안성 향상
  3. 직접적인 라우팅 가능 &rarr; 적은 지연 시간

<br>

## 서비스 워크로드 및 전략 & 구성
### 서비스 요소 및 전략 요약
  | 요소 | 전략 |
  | -- | -- |
  | 워크로드 | Deployment |
  | 확장 방식 | HPA |
  | 배포 방식 | Helm Chart &rarr; ArgoCD를 이용한 GitOps 배포 |
  | 롤링 업데이트 | RollingUpdate 전략 |
  | 복구 전략 | restartPolicy: Always <br>readinessProbe, livenessProbe |

### 워크로드: Deployment
  &rarr; **BE, FE, AI 서버가 상태를 유지할 필요가 없고, 롤링 업데이트가 가능한 Deployment 선택!**   
  | 항목 | Deployment | StatefulSet | DaemonSet |
  | -- | -- | -- | -- |
  | 주요 목적 | **무상태 앱**, 웹 서버, **API 서버** 등 | 상태를 유지해야 하는 앱 | 에이전트/로그 수집기 등 |
  | Pod 이름 | 랜덤 | 고정 | 고정 |
  | 스토리지 | HostPath, PVC | 각 Pod 당 PVC | HostPath, PVC |
  | 순서 보장 | 없음 | 순차 자동 생성 | Node 당 1개씩 순차 자동 생성 |
  | 롤링 업데이트 | 가능 (기본 기능) | 가능하지만 순차적으로 업데이트됨 (주의 필요) | 전체 Node에 순차적 적용 (리소스 적으면 빠름) |
  | 재시작 정책 | 새로 생성 (명칭 변경) | 새로 생성 (명칭 동일) | Node 재기동 시 재시작 |
  | 사용 스택 | Nginx: Ingress Controller <br>Next.js: FrontEnd <br>SpringBoot: BackEnd <br>FastAPI: AI | MySQL <br>Redis <br>Qdrant | Fluentd: 로그 수집 <br>Prometheus Node Exporter: 상태 모니터링 <br>Calico: CNI |


### 확장 방식 (스케일 전략): HPA + Cluster AutoScaler
  - **HPA로 일정량의 Pod의 리소스 이상을 사용할 때 1차 스케일 아웃,**    
  - **스케일 아웃된 Pod 이상으로 부하가 올 때 Cluster AutoScaler로 2차 스케일 아웃**    

  | 확장 방식 | 방식 (부하가 걸렸을 때) | 장점 | 단점 |
  | -- | -- | -- | -- |
  | HPA | Pod 수 조절 | 자동화, 메트릭 기반 정밀 조절 | Pod 리소스 할당량 고정 |
  | VPA | Pod의 리소스 조절 | 리소스 최적화에 유리 | 재시작 필요 <br>→ 중단에 민감한 서비스에 불리 |
  | Cluster AutoScaler | Node 수 조절 | 인프라 자원 최적화 | Pod 스케일 아웃을 먼저 유도해야 효과 있음 |
  | Manual Scaling | 수동으로 Pod 수 조절 <br>(`kubectl scale`) | 제어가 명확 | 자동화 부족, 실시간 대응 불가 |


### 스토리지 설정: PV
- 챌린지 생성 및 인증 시 이미지를 저장해야 하며, 이를 Backend를 거쳐 통신하기 때문에 필수적으로 사용해야 함.
- 사진 데이터 뿐만 아니라 세션, Redis, Qdrant의 벡터 데이터 또한 저장해야 하기 때문에 PV를 적용함.

### 수정 권한 전략: 
- 보안성 유지 차원으로 각 스택 (FE, BE, AI)만 관리 가능하도록 RoleBind를 적용
- ClusterRoleBind는 스택 관리자가 아닌 인프라 관리자 (@jchanho99, @pieceofizzy) 만 할당

<br>

---

# ☸️ 설정 명세 & 실행 코드 (왜? / 어떻게? / 얼마나?)

## ✅ 네트워크 구성 (CIDR, Service, Ingress)

### 왜?
- 서비스 접근 제어 및 외부/내부 트래픽을 분리하여 보안성과 유연성을 강화하기 위함.
- Pod 간 통신은 내부 DNS를 통해 연결하고, 외부 노출은 Ingress Controller를 통해 통합 관리하기 위함.

### 어떻게?
- **Service**: `ClusterIP`로 설정하여 클러스터 내부 통신 전용 구성
- **Ingress**: NGINX Ingress Controller를 통해 외부 트래픽 수신
  - 경로 기반(Path-based) 라우팅 (`/`, `/api`, `/ai`)
  - cert-manager를 통한 Let's Encrypt TLS(HTTPS) 적용
  - 외부 IP는 AWS Route53 + Elastic IP 연결

| 항목 | 구성 |
|------|------|
| Service Type | ClusterIP |
| Ingress Controller | nginx-ingress (NodePort로 노출) |
| TLS 인증서 | cert-manager + Let's Encrypt |
| 외부 도메인 연결 | AWS Route53 A레코드 → EIP |

### 얼마나?
- Namespace 별(DEV, STAGE, PROD) 분리 운영
- 모든 서비스(FE, BE, AI)는 별도 Ingress 경로로 분리 매핑

---

## ✅ 워크로드 전략 (Deployment / StatefulSet, 장애 시 대응 방안)

### 왜?
- 무중단 배포, 자동 복구, 수평 확장이 용이한 구조를 위해 `Deployment` 리소스를 사용.

### 어떻게?
- **Deployment**로 모든 워크로드 운영
- 장애 발생 시:
  - `restartPolicy: Always`로 Pod 자동 재시작
  - `readinessProbe`, `livenessProbe` 설정으로 헬스 체크 및 문제 감지

| 항목 | 설정 |
|------|------|
| 워크로드 타입 | Deployment |
| 장애 대응 | restartPolicy: Always, Liveness/Readiness Probe 설정 |
| 배포 전략 | RollingUpdate 방식 (무중단 배포) |

### 얼마나?
- 초기 레플리카 수: FE(2개), BE(3개), AI(2개)
- 필요에 따라 동적으로 HPA로 확장 가능

---

## ✅ 스케일 전략

### 왜?
- 트래픽 부하에 따라 Pod 수를 자동으로 조정하여 비용 효율성과 안정성을 확보하기 위함.

### 어떻게?
- **Horizontal Pod Autoscaler (HPA)** 적용
- **Metrics Server**를 설치하여 Pod CPU 사용률 모니터링
- CPU 사용률 70% 초과 시 Pod 수 자동 확장

| 항목 | 설정 |
|------|------|
| 스케일 방법 | HPA (CPU 기준 스케일 아웃/인) |
| 스케일 트리거 | CPU 70% 초과 시 Pod 증가 |
| 모니터링 도구 | Metrics Server |

### 얼마나?
- 기본 2~3개의 Pod로 운영
- 최대 5배 이상 확장 가능 (HPA maxReplicas 설정)

---

## ✅ CI / CD

### 왜?
- 자동화된 배포를 통해 빠르고 일관된 업데이트를 제공하고, 수작업 오류를 방지하기 위함.

### 어떻게?
- **CI**: GitHub Actions
  - Helm Chart 패키징 및 GitHub Repository 자동 Push
- **CD**: ArgoCD
  - Helm Chart를 GitOps 방식으로 Kubernetes 클러스터에 자동 배포
  - ArgoCD Sync 및 Health 상태 모니터링 지원

| 항목 | 설정 |
|------|------|
| CI 도구 | GitHub Actions |
| CD 도구 | ArgoCD |
| 배포 방식 | Helm Chart 기반 GitOps |
| 롤백 지원 | Helm rollback, kubectl rollout undo, ArgoCD Sync History rollback |

### 얼마나?
- DEV → STAGE → PROD 세 가지 환경에 동일한 배포 파이프라인 구성
- 모든 변경사항은 GitOps로 관리, 수동 개입 최소화

---

## ✅ 롤백 전략 (Helm / kubectl / ArgoCD)

### 왜?
- 장애 발생 시 빠르게 이전 정상 상태로 복구하여 서비스 다운타임 최소화하기 위함.

### 어떻게?
- **Helm 롤백**:
  - 이전 Helm Release revision으로 롤백
  ```bash
  helm list -n [namespace]
  helm history [release-name] -n [namespace]
  helm rollback [release-name] [revision-number] -n [namespace]
  ```
- **kubectl 롤백**:
  - Deployment 수준에서 최근 정상 버전으로 롤백
  ```bash
  kubectl rollout history deployment/[deployment-name] -n [namespace]
  kubectl rollout undo deployment/[deployment-name] -n [namespace]
  ```
- **ArgoCD 롤백**:
  - UI에서 `App → History → Rollback` 클릭
  - 또는 CLI로 롤백 실행

### 얼마나?
- Helm Release 기준 5개 이상의 revision 히스토리 유지
- Deployment rollout revision도 기본 10개 이상 기록
- ArgoCD 자동화된 rollback history 지원 (수 분 내 복구 가능)

---

# 📋 전체 아키텍처 요약 흐름

```
개발자 커밋 (GitHub)
  ↓
GitHub Actions (Helm Chart 빌드 & Push)
  ↓
GitHub Repository
  ↓
ArgoCD (Helm Chart GitOps Sync)
  ↓
Kubernetes 클러스터 (DEV, STAGE, PROD Namespace)
  ↓
Deployment → Service (ClusterIP) → Ingress Controller
  ↓
사용자 접근 (AWS Route53 + Elastic IP + Let's Encrypt TLS)
```