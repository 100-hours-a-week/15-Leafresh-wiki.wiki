## 🖼️ CD 파이프라인 흐름도

![CD 파이프라인 흐름도](https://github.com/user-attachments/assets/cc584e8f-b052-46bf-9600-c3d3fb0abde4)

* Dev, Stage, Prod VPC를 생성했다고 가정함.
<br>

## 📄 CD 설계 설명서

### 🧰 배포 프로세스의 변화
| 항목 | CD 도입 전 | CD 도입 후 |
|---|---|---|
| **테스트** | 로컬 환경에서 테스트 | 자동화된 린트, 단위/통합 테스트 수행 |
| **빌드** | 로컬 환경에서 빌드 | Github Actions Runner 서버에서 자동 빌드 |
| **배포 방식** | scp, ssh 명령어를 이용한 직접 배포 | yml 배포 스크립트를 활용한 자동 배포 |
| **배포 환경** | 단일 운영 환경 | DEV → STAGE → PROD 등 다중 환경 분리 |
| **롤백 방식** | 수동 복구, 재배포 필요 | 자동 롤백, 이전 버전 재배포 가능 |
| **배포 안정성** | 수동 확인, 오류 발생 시 대응 어려움 | 헬스체크 기반 자동 확인 및 오류 감지 |
| **속도 및 효율** | 사람이 실수할 가능성 농후함 | 빠르고 안정적, 재현 가능 |

---

### 🎯 선택한 배포 전략: Blue-Green 배포 / Continuous **Delivery**

- 현재 사용자가 연결되어 있는 서버를 Blue, 업데이트된 서버를 Green이라 명칭함.
- Blue 사이즈만큼의 Green 서버를 생성한 후, Load Balancer만 Green으로 옮김. 
- 빠른 롤백이 가능해, 장애 대응 상황에서 짧은 시간 내에 복구 가능함.
- Recreate를 사용하지 않는 이유: 한 번에 모든 서버를 내렸다 올리는 시간이 오래 걸려, 서비스 운영에 타격을 미칠 것이라 판단함.
- Stage, Prod 서버에 올릴 때, 자동으로 배포되는 것보다 한번 더 사람의 검증을 받고 올리는 것이 안전할 것이라 판단함.

---

### 🚀 CD 도입 시 이로운 점

1. **빠른 배포**
    - 브랜치에 코드를 병합하면 배포가 자동으로 이루어짐.
1. **무중단 배포 가능**
    - 서비스 중단 없이 24/7 계속 서비스를 수행할 수 있음.
1. **빠른 피드백 적용**
    - 자동으로 테스트와 배포가 이루어지며, 에러 및 성능 이슈를 바로 수정 가능함.
1. **협업 효율 향상**
    - 개발자들이 같은 파이프라인을 사용해 개발 속도가 높아짐.
1. **릴리즈 횟수 부담 감소**
    - 수동 릴리즈 시 버그 픽스에 소요되는 시간 절약 가능.

---

### 🔒 환경 변수 & Secrets

| 이름 | 종류 | 사용 이유 |
| -- | -- | -- |
|`GCE_SSH_KEY` | secrets | GCE 서버에 접속하기 위한 개인 키|
|`DISCORD_WEBHOOK_URL` |secrets| Discord Webhook 주소|
|`GCE_HOST_DEV` | 환경 변수 | DEV 인스턴스 IP 주소|
|`GCE_HOST_STAGE` | 환경 변수 | STAGE 인스턴스 IP 주소|
|`GCE_HOST_PROD` | 환경 변수 | PROD 인스턴스 IP 주소|
|`GCE_USER` | 환경 변수 | SSH 접속 사용자 이름|
|`pm2` | 환경변수 | FE 서버(Node.js) 구동을 위한 프로세스 매니저 (npm run start 유지용)|
|`GREN_DIR`, `BLUE_DIR`, `LIVE_LINK` | 환경변수 | GREEN 서버 디렉토리 경로, BLUE 서버 디렉토리 경로, <br>현재 운영 버전의 심볼릭 링크 경로, 현재 운영 버전의 실제 링크 경로 |

<br>

## 🧱 CD 구성 스크립트
### 📖 스크립트 부분 별 설명

<details>
<summary> Backend용 CD YML </summary>

#### 트리거 조건
```yaml
name: BE CD - DEV

on:
  workflow_run:
    workflows: ["BE CI"]               # ci-be.yml에서 정의한 name
    types:
      - completed
    branches:
      - dev

jobs:
  deploy-if-ci-success:
    if: ${{ github.event.workflow_run.conclusion == 'success' }}
    name: CD to DEV GCE
    runs-on: ubuntu-latest
```

---

#### 코드 배포
```yaml
    steps:
      - name: Download Build Artifact from CI                                # artifacts에서 빌드 파일 다운로드
        uses: actions/download-artifact@v3
        with:
          name: be-build
          path: backend-build

      - name: Setup SSH                                                      # GCE와 SSH 연결 준비
        run: |
          echo "${{ secrets.SSH_KEY_DEV }}" > key.pem
          chmod 600 key.pem

      - name: Deploy to GCE (Blue-Green)                                     # Blue-Green 배포 방식 적용
        run: |
          GREEN_DIR="/home/user/backend-green"
          BLUE_DIR="/home/user/backend-blue"
          LIVE_LINK="/home/user/backend"

          ssh -i key.pem user@${{ secrets.DEV_GCE_IP }} << 'ENDSSH'
            CURRENT_LINK=$(readlink -f $LIVE_LINK)
            if [[ "$CURRENT_LINK" == "$BLUE_DIR" ]]; then
              NEXT_DIR="$GREEN_DIR"
            else
              NEXT_DIR="$BLUE_DIR"
            fi
            rm -rf \$NEXT_DIR
            mkdir -p \$NEXT_DIR
          ENDSSH

          scp -i key.pem backend-build/*.jar user@${{ secrets.DEV_GCE_IP }}:\$NEXT_DIR/app.jar           # 배포할 jar 업로드

          
          ssh -i key.pem user@${{ secrets.DEV_GCE_IP }} << 'ENDSSH'                                      # 실행 및 헬스체크
            nohup java -jar \$NEXT_DIR/app.jar --server.port=8081 > \$NEXT_DIR/app.log 2>&1 &
            sleep 10
            if curl -sf http://localhost:8081/health; then
              echo "BE Health check success."
              pkill -f 'java -jar' || true
              ln -sfn \$NEXT_DIR $LIVE_LINK
              nohup java -jar \$NEXT_DIR/app.jar > \$NEXT_DIR/app.log 2>&1 &
            else
              echo "BE Health check failed."
              pkill -f 'java -jar' | grep 8081 || true
              exit 1
            fi
          ENDSSH
```
</details>

<details>
<summary> Frontend용 CD YML </summary>

#### 트리거 조건
```yaml
name: FE CD - DEV

on:
  workflow_run:
    workflows: ["FE CI"]
    types:
      - completed
    branches:
      - dev

jobs:
  deploy-if-ci-success:
    if: ${{ github.event.workflow_run.conclusion == 'success' }}
    name: CD to DEV GCE
    runs-on: ubuntu-latest
```


---

#### 코드 배포
```yaml
    steps:
      - name: Download Build Artifact from CI                                   # artifacts에 업로드 된 빌드 파일 다운로드
        uses: actions/download-artifact@v3
        with:
          name: fe-build
          path: frontend-build

      - name: Setup SSH                                                         # GCE와 SSH 연결 준비
        run: |
          echo "${{ secrets.SSH_KEY_DEV }}" > key.pem
          chmod 600 key.pem

      - name: Deploy to GCE (Blue-Green)                                    # Blue-Green 배포 방식 적용
        run: |
          GREEN_DIR="/home/user/frontend-green"
          BLUE_DIR="/home/user/frontend-blue"
          LIVE_LINK="/home/user/frontend"

          ssh -i key.pem user@${{ secrets.DEV_GCE_IP }} << 'ENDSSH'
            CURRENT_LINK=$(readlink -f $LIVE_LINK)
            if [[ "$CURRENT_LINK" == "$BLUE_DIR" ]]; then
              NEXT_DIR="$GREEN_DIR"
            else
              NEXT_DIR="$BLUE_DIR"
            fi
            rm -rf \$NEXT_DIR
            mkdir -p \$NEXT_DIR
          ENDSSH

          scp -i key.pem -r frontend-build/* user@${{ secrets.DEV_GCE_IP }}:\$NEXT_DIR

          ssh -i key.pem user@${{ secrets.DEV_GCE_IP }} << 'ENDSSH'

            PORT=3001 pm2 start serve --name frontend-preview -- -s \$NEXT_DIR -l 3001             # PM2로 임시 포트에 실행
            sleep 10
            if curl -sf http://localhost:3001; then
              echo "FE Health check success."
              pm2 delete frontend || true
              ln -sfn \$NEXT_DIR $LIVE_LINK
              PORT=3000 pm2 start serve --name frontend -- -s \$LIVE_LINK -l 3000
              pm2 delete frontend-preview
            else
              echo "FE Health check failed."
              pm2 delete frontend-preview
              exit 1
            fi
          ENDSSH
```
</details>


<details>
<summary> AI용 CD YML </summary>

#### 트리거 조건
```yaml
name: AI CD - DEV

on:
  workflow_run:
    workflows: ["AI CI"]
    types:
      - completed
    branches:
      - dev

jobs:
  deploy-if-ci-success:
    if: ${{ github.event.workflow_run.conclusion == 'success' }}
    name: CD to DEV GCE
    runs-on: ubuntu-latest
```

---

#### 코드 배포
```yaml
    steps:
      - name: Download Build Artifact from CI                                            # artifacts에 업로드 된 빌드 파일 다운로드
        uses: actions/download-artifact@v3
        with:
          name: ai-build
          path: ai-build

      - name: Setup SSH                                                                  # GCE와 SSH 연결 준비
        run: |
          echo "${{ secrets.SSH_KEY_DEV }}" > key.pem
          chmod 600 key.pem

      - name: Deploy to GCE (Blue-Green)                                             # Blue-Green 배포 방식 적용
        run: |
          GREEN_DIR="/home/user/ai-green"
          BLUE_DIR="/home/user/ai-blue"
          LIVE_LINK="/home/user/ai"

          ssh -i key.pem user@${{ secrets.DEV_GCE_IP }} << 'ENDSSH'
            CURRENT_LINK=$(readlink -f $LIVE_LINK)
            if [[ "$CURRENT_LINK" == "$BLUE_DIR" ]]; then
              NEXT_DIR="$GREEN_DIR"
            else
              NEXT_DIR="$BLUE_DIR"
            fi
            rm -rf \$NEXT_DIR
            mkdir -p \$NEXT_DIR
          ENDSSH

          scp -i key.pem -r ai-build/* user@${{ secrets.DEV_GCE_IP }}:\$NEXT_DIR

          ssh -i key.pem user@${{ secrets.DEV_GCE_IP }} << 'ENDSSH'
            nohup \$NEXT_DIR/venv/bin/uvicorn main:app --host 0.0.0.0 --port 8001 > \$NEXT_DIR/app.log 2>&1 &
            sleep 10
            if curl -sf http://localhost:8001/health; then
              echo "AI Health check success."
              pkill -f 'uvicorn main:app' || true
              ln -sfn \$NEXT_DIR $LIVE_LINK
              nohup \$LIVE_LINK/venv/bin/uvicorn main:app --host 0.0.0.0 --port 8000 > \$LIVE_LINK/app.log 2>&1 &
            else
              echo "AI Health check failed."
              pkill -f 'uvicorn main:app' | grep 8001 || true
              exit 1
            fi
          ENDSSH
```
</details>