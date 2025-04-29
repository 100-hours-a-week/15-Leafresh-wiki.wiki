# 📖 kubeadm 도입 이유
## Docker 운영에서의 한계
**1. 확장성의 부족**
- VM 단위로 컨테이너를 운영하여, CPU와 RAM 등 자원 낭비.
- 트래픽 증가 시 자원 할당을 자유로이 수행하기 어려움.

**2. 빅뱅 배포와 다를 것 없는 시스템 다운 시 문제점**
- 서버에서 장애 발생 시 전체 서비스가 중단되어, 다운타임이 발생해 해당 시간동안 사용자의 서비스 사용이 어려움.
- 단순 Health Check 만으로는 정확한 문제 파악 어려움.

**3. 운영 시 발생하는 문제점**
- CI/CD와 컨테이너화를 적용해 빅뱅 배포에서의 수동 배포 방식을 일부 벗어나긴 했으나, 아직 완벽한 자동화라고 칭하기 어려움. 
  - 컨테이너 장애 시에도 자동으로 복구하는 체계가 부족함. 

<br>

## Kubeadm 도입 시 관점별 장점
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

<br>

---

# 🖼️ K8s 클러스터 아키텍처
![leafresh-cloud-architecture-v3a-kubeadm](https://github.com/user-attachments/assets/b86981d9-e4db-4a8b-b1fc-a62b5f98aed6)
 아키텍처






<br>

---


# 📄 오케스트레이션 설계 설명
## 클러스터 기본 구성 개요
  | 항목 | 결정 내용 | 근거 |
  | -- | -- | --|
  | 노드 수 | 1 Master, 4 Worker | - Master: <br>비용 절약을 위한 노드 1개 사용<br>운영성 확보 시 증가 가능<br>- Worker: <br>인프라 노드 (nginx ingress controller, ArgoCD)<br> 백엔드 노드<br> 프론트엔드 노드<br> DB 노드 |
  | 노드 통신 | 외부와 통신: `ClusterIP + Ingress` <br> 내부에서 통신: `ClusterIP + Internal DNS` | - 외부: 도메인 기반 라우팅 가능 <br>- 내부: 서비스 간 내부 호출 |
  | 서비스 별 Pod 레플리카 수 | FE: 2, BE: 3, DB: 3 | - 트래픽 부하 대비 다중 Pod 생성, 장애 시 이중화 고려 |
  | CNI | Calico | 보안성, 네트워크 정책 필요성 |
  | 워크로드 / 확장 방식 | Deployment /  HPA + Cluster AutoScaler | 무상태 앱, 자동 확장 |
  | 배포 방식 | Helm Chart + ArgoCD GitOps | 일관성 있고 안정적 배포 |
  | 스토리지 | PV(EBS) 적용 | 파일, 세션, 벡터 데이터 저장 |
  | 권한 관리 | RoleBinding 적용 | 최소 권한 원칙(Least Privilege) 강화 |

<br>

## 산정 근거 세부 내용
### Pod 산정 근거
  | 구성 노드 | 레플리카 수 | 산정 근거 |
  |---|---|---|
  | 프론트엔드 | 3 | 사용자 증가 대비 |
  | 인프라 | 2 (Nginx Controller: 1, ArgoCD: 1) | 인프라 정의 시 필요 최소 개수 |
  | 백엔드 | 3 | 안정적인 응답 처리 예상 |
  | DB | 3 (MySQL: 2, Redis: 1) | 상태 유지 및 장애 대비 / 복제 불필요한 단일 인스턴스 |


### 워크로드
  | 항목 | Deployment | StatefulSet | DaemonSet |
  | -- | -- | -- | -- |
  | 주요 목적 | **무상태 앱**, 웹 서버, **API 서버** 등 | 상태를 유지해야 하는 앱 | 에이전트/로그 수집기 등 |
  | Pod 이름 | 랜덤 | 고정 | 고정 |
  | 스토리지 | HostPath, PVC | 각 Pod 당 PVC | HostPath, PVC |
  | 순서 보장 | 없음 | 순차 자동 생성 | Node 당 1개씩 순차 자동 생성 |
  | 롤링 업데이트 | 가능 | 순차적으로 업데이트됨 | 전체 Node에 순차적으로 적용 |
  | 재시작 정책 | 새로 생성 (명칭 변경) | 새로 생성 (명칭 동일) | Node 재기동 시 재시작 |
  | **사용 스택** | Nginx: Ingress Controller <br>Next.js: FrontEnd <br>SpringBoot: BackEnd <br>FastAPI: AI | MySQL <br>Redis <br>Qdrant | Fluentd: 로그 수집 <br>Calico: CNI |

### CNI 네트워크 선택: Calico
- 왜 Calico를 선택했는가?
  1. 네트워크 정책 명확한 설정 가능 &rarr; AI 노드는 BE 노드와만 통신할 수 있도록 설정 가능
  2. 워크로드 기반 접근 제어 가능 &rarr; 보안성 향상
  3. 직접적인 라우팅 가능 &rarr; 적은 지연 시간

### 확장 방식 (스케일 전략): HPA + Cluster AutoScaler
- **HPA**로 **일정량의 Pod의 리소스 이상을 사용**할 때 1차 스케일 아웃,
- **스케일 아웃된 Pod 이상**으로 부하가 올 때 **Cluster AutoScaler**로 2차 스케일 아웃
- **모니터링 도구**
  | 항목 | 설정 |
  |------|------|
  | 스케일 방법 | HPA, Cluster AutoScaler |
  | 스케일 트리거 | CPU 70% 초과 시 Pod 증가 |
  | 모니터링 도구 | Metrics Server (`kubectl`을 이용한 기본 리소스 확인 서비스)<br>Garfana + Prometheus |

### 스토리지 설정: PV
- 챌린지 생성 및 인증 시 이미지를 저장해야 하며, 이를 Backend를 거쳐 통신하기 때문에 필수적으로 사용해야 함.
- 사진 데이터 뿐만 아니라 세션, Redis, Qdrant의 벡터 데이터 또한 저장해야 하기 때문에 PV를 적용함.

### 수정 권한 전략: 
- 보안성 유지 차원으로 각 스택 (FE, BE, AI)만 관리 가능하도록 RoleBind를 적용
- ClusterRoleBind는 스택 관리자가 아닌 인프라 관리자 (@jchanho99, @pieceofizzy) 만 할당

### 운영 및 롤백: 
#### 운영 환경 별 분리
- [운영 환경]-[개발 스택]으로 운영
  - 깔끔하게 Dev, Prod 별로 분리 가능
  - 관리하기 편함
  - **네이밍 규칙** 준수 시 쉽게 관리 가능
     - ``ai-service``, ``fe-deployment``, ``mysql-secret`` 등등

#### 롤백
- 서비스의 헬스체크 실패 또는 Unhealthy 시 작동
  - ``서비스 장애 확인`` &rarr; ``Github에서 rollback commit`` &rarr; ``ArgoCD에서 모니터링 중 캐치`` &rarr; ``rollback 성공``
  - CI를 Github Actions로 진행하기 때문에 간편함을 위해 Github rollback을 선택함

<br>

---

# ☸️ 실행 코드 (왜? / 어떻게? / 얼마나?)
## 네임스페이스
### 코드
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: dev                            # metadata를 변경하여 네임스페이스 변경
```


## 네트워크 구성
### Ingress
  ```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress                          # kind 지정
metadata:
  name: dev-ingress
  namespace: dev
spec:
  rules:
  - host: leafresh.com                 # host 도메인 입력
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: fe-svc
            port:
              number: 80
  ```
### Service
  ```yaml
apiVersion: v1
kind: Service
metadata:                               # 어떤 네임스페이스의 서비스인지 기재
  name: fe-svc
  namespace: dev
spec:
  selector:
    app: fe
  ports:
    - port: 80                          # 접속 포트
      targetPort: 3000                  # 접속하려는 노드의 포트
  type: ClusterIP
  ```
---

## 워크로드 전략 (Deployment / StatefulSet, 장애 시 대응 방안)
### Deployment
  ```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: fe-deployment
  namespace: dev
spec:
  replicas: 2                 # 레플리카 수 
  selector:
    matchLabels:
      app: fe
  template:
    metadata:
      labels:
        app: fe
    spec:
      restartPolicy: Always   # Pod 장애 발생 시 항상 재시작
      containers:
      - name: fe
        image: your-fe-image:latest
        ports:
        - containerPort: 3000
        resources:
          requests:
            cpu: "100m"
            memory: "256Mi"
          limits:
            cpu: "500m"
            memory: "512Mi"
        readinessProbe:        # 서비스 준비 상태 확인
          httpGet:
            path: /
            port: 3000
          initialDelaySeconds: 5
          periodSeconds: 10
          timeoutSeconds: 2
          failureThreshold: 3
        livenessProbe:         # 컨테이너 정상 동작 상태 확인
          httpGet:
            path: /
            port: 3000
          initialDelaySeconds: 10
          periodSeconds: 15
          timeoutSeconds: 3
          failureThreshold: 3
  ```
### StatefulSet (MySQL용)
```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mysql
  namespace: dev
spec:
  serviceName: "mysql"                    # Headless Service 이름
  replicas: 2
  selector:
    matchLabels:
      app: mysql
  template:
    metadata:
      labels:
        app: mysql
    spec:
      containers:
      - name: mysql
        image: mysql:8.0
        ports:
        - containerPort: 3306
        env:                              # secret 지정
        - name: MYSQL_ROOT_PASSWORD
          valueFrom:
            secretKeyRef:
              name: mysql-secret
              key: password
        volumeMounts:
        - name: mysql-persistent-storage
          mountPath: /var/lib/mysql
      restartPolicy: Always
  volumeClaimTemplates:
  - metadata:
      name: mysql-persistent-storage
    spec:
      accessModes: ["ReadWriteOnce"]
      resources:
        requests:
          storage: 20Gi

```

---

## 스케일 전략
### HPA
  ```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: fe-hpa
  namespace: dev
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: fe-deployment                   # HPA를 적용하려는 target 지정
  minReplicas: 2
  maxReplicas: 5
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  ```
---

## 롤백 전략 (Helm / kubectl / ArgoCD)
### Helm 롤백
  - 이전 Helm Release revision으로 롤백
  ```bash
  helm list -n [namespace]
  helm history [release-name] -n [namespace]
  helm rollback [release-name] [revision-number] -n [namespace]
  ```
### kubectl 롤백
  - Deployment 수준에서 최근 정상 버전으로 롤백
  ```bash
  kubectl rollout history deployment/[deployment-name] -n [namespace]
  kubectl rollout undo deployment/[deployment-name] -n [namespace]
  ```
### ArgoCD 롤백
  - UI에서 `App → History → Rollback` 클릭
  - 또는 CLI로 롤백 실행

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