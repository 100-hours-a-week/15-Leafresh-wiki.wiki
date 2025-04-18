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
|`GCE_USER` | secrets | SSH 접속 사용자 이름|
|`DISCORD_WEBHOOK_URL` |secrets| Discord Webhook 주소|
|`GCE_DEV_HOST_BE`, `GCE_STAGE_HOST_BE`, `GCE_PROD_HOST_BE` | 환경 변수 | BE용 DEV, STAGE, PROD 인스턴스 IP 주소|
|`GCE_DEV_HOST_FE`, `GCE_STAGE_HOST_FE`, `GCE_PROD_HOST_FE` | 환경 변수 | FE용 DEV, STAGE, PROD 인스턴스 IP 주소|
|`GCE_DEV_HOST_AI`, `GCE_STAGE_HOST_AI`, `GCE_PROD_HOST_AI` | 환경 변수 | AI용 DEV, STAGE, PROD 인스턴스 IP 주소|
|`pm2` | 환경변수 | FE 서버(Node.js) 구동을 위한 프로세스 매니저 (npm run start 유지용)|
|`GREN_DIR`, `BLUE_DIR`, `LIVE_LINK` | 환경변수 | GREEN 서버 디렉토리 경로, BLUE 서버 디렉토리 경로, <br>현재 운영 버전의 심볼릭 링크 경로, 현재 운영 버전의 실제 링크 경로 |

<br>

## 🧱 CD 구성 스크립트
### 📖 스크립트 부분 별 설명

<details>
<summary> Backend용 CD YML </summary>

```yaml
name: BE CD

on:
  workflow_run:
    workflows: ["BE CI"]
    types:
      - completed
  workflow_dispatch:
    inputs:
      environment:
        description: 'Target environment to deploy (stage or prod)'
        required: true
        type: choice
        options:
          - stage
          - prod

jobs:
  deploy:
    name: Deploy to GCE (Blue-Green)
    runs-on: ubuntu-latest
    if: |
      (github.event_name == 'workflow_run' &&
       github.event.workflow_run.conclusion == 'success' &&
       github.event.workflow_run.head_branch == 'develop') ||
      github.event_name == 'workflow_dispatch'

    steps:
      - name: Determine Environment
        id: env
        run: |
          if [ "${{ github.event_name }}" == "workflow_dispatch" ]; then
            TARGET="${{ github.event.inputs.environment }}"
          else
            TARGET="develop"
          fi

          echo "branch=$TARGET" >> $GITHUB_OUTPUT

          if [[ "$TARGET" == "develop" ]]; then
            echo "host=${{ secrets.GCE_DEV_HOST_BE }}" >> $GITHUB_OUTPUT
          elif [[ "$TARGET" == "stage" ]]; then
            echo "host=${{ secrets.GCE_STAGE_HOST_BE }}" >> $GITHUB_OUTPUT
          elif [[ "$TARGET" == "prod" ]]; then
            echo "host=${{ secrets.GCE_PROD_HOST_BE }}" >> $GITHUB_OUTPUT
          else
            echo "❌ Unknown environment: $TARGET"
            exit 1
          fi

      - name: Determine Artifact Name
        id: artifact
        run: |
          if [ "${{ github.event_name }}" == "workflow_dispatch" ]; then
            TARGET="${{ github.event.inputs.environment }}"
          else
            TARGET="develop"
          fi

          if [[ "$TARGET" == "develop" ]]; then
            ARTIFACT_NAME="be-build-dev"
          elif [[ "$TARGET" == "stage" ]]; then
            ARTIFACT_NAME="be-build-stage"
          elif [[ "$TARGET" == "prod" ]]; then
            ARTIFACT_NAME="be-build-prod"
          fi

          echo "artifact_name=$ARTIFACT_NAME" >> $GITHUB_OUTPUT

      - name: Download Build Artifact
        uses: actions/download-artifact@v3
        with:
          name: ${{ steps.artifact.outputs.artifact_name }}
          path: ./release

      - name: Determine Blue-Green Port
        id: port
        run: |
          CURRENT=$(curl -s -o /dev/null -w "%{http_code}" http://${{ steps.env.outputs.host }}:8081/health || echo "000")
          if [[ "$CURRENT" == "200" ]]; then
            echo "green_port=8082" >> $GITHUB_OUTPUT
            echo "old_port=8081" >> $GITHUB_OUTPUT
          else
            echo "green_port=8081" >> $GITHUB_OUTPUT
            echo "old_port=8082" >> $GITHUB_OUTPUT
          fi

      - name: SSH Deploy
        uses: appleboy/ssh-action@v0.1.10
        with:
          host: ${{ steps.env.outputs.host }}
          username: ${{ secrets.GCE_USER }}
          key: ${{ secrets.GCE_SSH_KEY }}
          script: |
            set -e
            mkdir -p ~/app/releases
            pkill -f "java.*${{ steps.port.outputs.green_port }}" || true
            mv release/*.jar ~/app/releases/app.jar
            nohup java -jar ~/app/releases/app.jar --server.port=${{ steps.port.outputs.green_port }} > ~/app/app.log 2>&1 &

      - name: Health Check
        run: |
          for i in {1..10}; do
            if curl -sSf http://${{ steps.env.outputs.host }}:${{ steps.port.outputs.green_port }}/health; then
              echo "✅ Health check passed"
              exit 0
            fi
            sleep 3
          done
          echo "❌ Health check failed"
          exit 1

      - name: Switch Traffic to New Port
        run: |
          ssh -i ~/.ssh/deploy-key -o StrictHostKeyChecking=no ${{ secrets.GCE_USER }}@${{ steps.env.outputs.host }} << EOF
            sudo iptables -t nat -F
            sudo iptables -t nat -A PREROUTING -p tcp --dport 80 -j REDIRECT --to-port ${{ steps.port.outputs.green_port }}
EOF

      - name: Rollback if Failed
        if: failure()
        run: |
          ssh -i ~/.ssh/deploy-key -o StrictHostKeyChecking=no ${{ secrets.GCE_USER }}@${{ steps.env.outputs.host }} << EOF
            sudo iptables -t nat -F
            sudo iptables -t nat -A PREROUTING -p tcp --dport 80 -j REDIRECT --to-port ${{ steps.port.outputs.old_port }}
EOF

  notify:
    name: Discord Notification
    needs: deploy
    runs-on: ubuntu-latest
    if: always()
    steps:
      - name: Send Result to Discord
        run: |
          RESULT="✅ 배포 성공"
          if [ "${{ needs.deploy.result }}" != "success" ]; then
            RESULT="❌ 배포 실패 (롤백됨)"
            FAIL_STEP=$(jq -r '.steps[] | select(.conclusion == "failure") | .name' $GITHUB_WORKSPACE/../_temp/*/deploy/step-summary*.json 2>/dev/null || echo "알 수 없음")
            RESULT+="\n실패한 단계: $FAIL_STEP"
          fi

          TARGET="${{ github.event.inputs.environment || 'develop' }}"
          curl -H "Content-Type: application/json" \
               -X POST \
               -d "{\"username\": \"GitHub Actions\", \"content\": \"[BE CD][$TARGET] $RESULT - ${{ github.repository }} @ ${{ github.sha }}\"}" \
               ${{ secrets.DISCORD_WEBHOOK_URL }}
```
</details>

<details>
<summary> Frontend용 CD YML </summary>

```yaml
name: FE CD

on:
  workflow_dispatch:
    inputs:
      environment:
        description: 'Target environment to deploy (stage or prod)'
        required: true
        type: choice
        options:
          - stage
          - prod
  workflow_run:
    workflows: ["FE CI"]
    types:
      - completed

jobs:
  deploy:
    name: Deploy to GCE (Blue-Green)
    runs-on: ubuntu-latest
    if: |
      (github.event_name == 'workflow_run' &&
       github.event.workflow_run.conclusion == 'success' &&
       github.event.workflow_run.head_branch == 'develop') ||
      github.event_name == 'workflow_dispatch'

    steps:
      - name: Determine Environment
        id: env
        run: |
          if [ "${{ github.event_name }}" == "workflow_dispatch" ]; then
            TARGET="${{ github.event.inputs.environment }}"
          else
            TARGET="develop"
          fi

          echo "branch=$TARGET" >> $GITHUB_OUTPUT

          if [[ "$TARGET" == "develop" ]]; then
            echo "host=${{ secrets.GCE_DEV_HOST_FE }}" >> $GITHUB_OUTPUT
          elif [[ "$TARGET" == "stage" ]]; then
            echo "host=${{ secrets.GCE_STAGE_HOST_FE }}" >> $GITHUB_OUTPUT
          elif [[ "$TARGET" == "prod" ]]; then
            echo "host=${{ secrets.GCE_PROD_HOST_FE }}" >> $GITHUB_OUTPUT
          fi

      - name: Determine Artifact Name
        id: artifact
        run: |
          if [ "${{ github.event_name }}" == "workflow_dispatch" ]; then
            TARGET="${{ github.event.inputs.environment }}"
          else
            TARGET="develop"
          fi

          if [[ "$TARGET" == "develop" ]]; then
            ARTIFACT_NAME="fe-build-dev"
          elif [[ "$TARGET" == "stage" ]]; then
            ARTIFACT_NAME="fe-build-stage"
          elif [[ "$TARGET" == "prod" ]]; then
            ARTIFACT_NAME="fe-build-prod"
          fi

          echo "artifact_name=$ARTIFACT_NAME" >> $GITHUB_OUTPUT

      - name: Download Artifact
        uses: actions/download-artifact@v3
        with:
          name: ${{ steps.artifact.outputs.artifact_name }}
          path: ./release

      - name: Upload and Deploy (FE)
        uses: appleboy/ssh-action@v0.1.10
        with:
          host: ${{ steps.env.outputs.host }}
          username: ${{ secrets.GCE_USER }}
          key: ${{ secrets.GCE_SSH_KEY }}
          script: |
            mkdir -p ~/frontend/releases
            rm -rf ~/frontend/releases/*
            cp -r ./release/.next ~/frontend/releases
            pm2 reload frontend --watch || pm2 start 'npm run start' --name frontend

  notify:
    name: Discord Notification
    needs: deploy
    runs-on: ubuntu-latest
    if: always()
    steps:
      - name: Send Result to Discord
        run: |
          RESULT="✅ 배포 성공"
          if [ "${{ needs.deploy.result }}" != "success" ]; then
            RESULT="❌ 배포 실패"
          fi

          TARGET="${{ github.event.inputs.environment || 'develop' }}"
          curl -H "Content-Type: application/json" \
               -X POST \
               -d "{\"username\": \"GitHub Actions\", \"content\": \"[FE CD][$TARGET] $RESULT - ${{ github.repository }} @ ${{ github.sha }}\"}" \
               ${{ secrets.DISCORD_WEBHOOK_URL }}
```
</details>


<details>
<summary> AI용 CD YML </summary>

```yaml
name: AI CD

on:
  workflow_dispatch:
    inputs:
      environment:
        description: 'Target environment to deploy (stage or prod)'
        required: true
        type: choice
        options:
          - stage
          - prod
  workflow_run:
    workflows: ["AI CI"]
    types:
      - completed

jobs:
  deploy:
    name: Deploy to GCE (Blue-Green)
    runs-on: ubuntu-latest
    if: |
      (github.event_name == 'workflow_run' &&
       github.event.workflow_run.conclusion == 'success' &&
       github.event.workflow_run.head_branch == 'develop') ||
      github.event_name == 'workflow_dispatch'

    steps:
      - name: Determine Environment
        id: env
        run: |
          if [ "${{ github.event_name }}" == "workflow_dispatch" ]; then
            TARGET="${{ github.event.inputs.environment }}"
          else
            TARGET="develop"
          fi

          echo "branch=$TARGET" >> $GITHUB_OUTPUT

          if [[ "$TARGET" == "develop" ]]; then
            echo "host=${{ secrets.GCE_DEV_HOST_AI }}" >> $GITHUB_OUTPUT
          elif [[ "$TARGET" == "stage" ]]; then
            echo "host=${{ secrets.GCE_STAGE_HOST_AI }}" >> $GITHUB_OUTPUT
          elif [[ "$TARGET" == "prod" ]]; then
            echo "host=${{ secrets.GCE_PROD_HOST_AI }}" >> $GITHUB_OUTPUT
          fi

      - name: Determine Artifact Name
        id: artifact
        run: |
          if [ "${{ github.event_name }}" == "workflow_dispatch" ]; then
            TARGET="${{ github.event.inputs.environment }}"
          else
            TARGET="develop"
          fi

          if [[ "$TARGET" == "develop" ]]; then
            ARTIFACT_NAME="ai-build-dev"
          elif [[ "$TARGET" == "stage" ]]; then
            ARTIFACT_NAME="ai-build-stage"
          elif [[ "$TARGET" == "prod" ]]; then
            ARTIFACT_NAME="ai-build-prod"
          fi

          echo "artifact_name=$ARTIFACT_NAME" >> $GITHUB_OUTPUT

      - name: Download Artifact
        uses: actions/download-artifact@v3
        with:
          name: ${{ steps.artifact.outputs.artifact_name }}
          path: ./release

      - name: Upload and Deploy (AI)
        uses: appleboy/ssh-action@v0.1.10
        with:
          host: ${{ steps.env.outputs.host }}
          username: ${{ secrets.GCE_USER }}
          key: ${{ secrets.GCE_SSH_KEY }}
          script: |
            mkdir -p ~/ai/releases
            rm -rf ~/ai/releases/*
            cp -r ./release/* ~/ai/releases/
            pkill -f uvicorn || true
            nohup uvicorn app.main:app --port 8000 --host 0.0.0.0 > ~/ai/app.log 2>&1 &

  notify:
    name: Discord Notification
    needs: deploy
    runs-on: ubuntu-latest
    if: always()
    steps:
      - name: Send Result to Discord
        run: |
          RESULT="✅ 배포 성공"
          if [ "${{ needs.deploy.result }}" != "success" ]; then
            RESULT="❌ 배포 실패"
          fi

          TARGET="${{ github.event.inputs.environment || 'develop' }}"
          curl -H "Content-Type: application/json" \
               -X POST \
               -d "{\"username\": \"GitHub Actions\", \"content\": \"[AI CD][$TARGET] $RESULT - ${{ github.repository }} @ ${{ github.sha }}\"}" \
               ${{ secrets.DISCORD_WEBHOOK_URL }}
```
</details>