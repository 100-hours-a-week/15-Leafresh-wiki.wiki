## 🖼️ CD 파이프라인 흐름도
![CD_pipeline_flow](https://github.com/user-attachments/assets/d9829c69-339d-436f-99e4-b048b2892962)


## 📄 CD 설계 설명서

### 🔨 우리가 선택한 CD tool + 배포 방법: Github Actions + GCP 단일 GCE

1. **단기 프로젝트의 특성**
  - 사용하기 쉬운 툴로 사용해 작업 효율성을 높이는 방식이 좋은 방법이라 생각함.
  - CI에서도 동일한 툴을 사용함.
2. **빅뱅배포 아키텍처를 유지한 상태에서 접근**
  - 직접 콘솔로 입력해서 배포하는 것보다 얼마나 효율적으로 변했는지 확인하기 위함.
  - 무중단 배포를 직접 할 수 있어 실력 향상에 도움이 될 것이라 판단함.

> - 추후 환경 다중화 작업 때 변동될 수 있음.
---

### 🧰 빅뱅 배포 프로세스의 변화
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

### 🎯 선택한 배포 전략: Blue-Green 배포 / Continuous Delivery
#### Delivery를 적용한 이유
- 자동으로 배포되는 설정보다, 한번 더 사람의 검증을 받고 올리는 것이 안전할 것이라 판단함.
- 단기 프로젝트인 만큼, 개발자가 수정한 코드가 정상적으로 작동하는 지 확인하는 상황이 자주 발생할 것 같아 선택함.

<br>

#### Blue-Green 배포 조건 및 진행 순서
- 현재 사용자가 연결되어 있는 서버를 Blue, 업데이트된 서버를 Green이라 명칭함.
  - 현재 구동 중인 서버는 `blue(이름 변경 가능)`이라는 디렉토리 내에서 구동 중임.
1. CI까지 통과한 경우, 각 환경에 맞는 빌드 파일을 같은 GCE 환경에 다운로드.
2. `green(이름 변경 가능)`이라는 명칭의 디렉토리에 빌드 파일을 설치.
3. `green` 디렉토리의 헬스 체크 진행.
3. 헬스 체크를 통과한 경우, 기존에 배포되던 도메인의 링크를 Green으로 전환함. 
4. 서비스를 재시작해 변경 사항 적용.

#### Blue-Green 배포 적용 시 장단점
|유형|설명|
|--|--|
|장점|- 빠른 롤백이 가능해, 장애 대응 상황에서 링크 변환 만으로 짧은 시간 내에 복구 가능함. <br> - 단일 운영 서버로, 비용 절감 가능.|
|단점|- 단일 VM의 스토리지 크키가 기존 크기 대비 2배. <br> - 포트 포워딩 및 프록시를 관리해야 함.|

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

## 💥 발생할 수 있는 문제점과 해결볍

### 🫨 사이드 이펙트 설명 및 해결 방법
|상황|설명|해결볍|
|--|--|--|
|DB 마이그레이션 오류|스키마 변경 후, 삭제된 컬럼을 여전히 참조하는 등의 충돌 발생|Green으로 트래픽을 전송하여 테스트 후 적용|
|세션/캐시 호환 문제|배포 전후 세션 구조가 달라져 사용자 로그인이 풀림|Green 배포쪽에만 새로운 세션/캐시 적용|
|비호환 API 변경|프론트와 백엔드 버전 불일치로 API 호출 실패|API 버저닝 도입|

---

### 😱 성능 실패 설명 및 해결 방법
|유형|예시|해결볍|
|--|--|--|
|DB 쿼리 최적화 실패|비효율적인 조인이나 인덱스 누락으로 느려짐|Green에서 새 쿼리 테스트, APM 적용|
|스레드 블로킹|동시 요청이 몰리면 블로킹으로 성능 저하|병렬 부하 테스트를 진행|
|CPU 과다 사용|불필요한 객체 생성, 또는 루프 현상|CPU 사용량과 코드를 분석해 문제점 발견 및 수정|

<br>

## 🧱 CD 구성 스크립트
### 📖 스크립트 부분 별 설명

<details>
<summary> Backend용 CD YML </summary>

#### BE: 트리거되는 조건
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
```

#### BE: 환경 별 Build 파일 다운로드 후 Blue-Green 배포 방식으로 적용
```yaml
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
      - name: Determine Environment                                       # 적용 환경 확인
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

      - name: Determine Artifact Name                                    # 적용 환경에 맞는 Build 파일 확인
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

      - name: Download Build Artifact                                    # 적용 환경에 맞는 Build 파일 다운로드
        uses: actions/download-artifact@v3
        with:
          name: ${{ steps.artifact.outputs.artifact_name }}
          path: ./release

      - name: Determine Blue-Green Port                                  # 버전 별 port 환경변수로 저장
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

      - name: SSH Deploy                                                 # 각 환경에 SSH로 접속 후 배포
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
```

#### 헬스 체크
```yaml
      - name: Health Check                                               # 헬스 체크 실행
        run: |
          for i in {1..10}; do
            if curl -sSf http://${{ steps.env.outputs.host }}:${{ steps.port.outputs.green_port }}/health; then
              echo "Health check passed"
              exit 0
            fi
            sleep 3
          done
          echo "Health check failed"
          exit 1

      - name: Switch Traffic to New Port                                 # 성공 시: Port 변경
        run: |
          ssh -i ~/.ssh/deploy-key -o StrictHostKeyChecking=no ${{ secrets.GCE_USER }}@${{ steps.env.outputs.host }} << EOF
            sudo iptables -t nat -F
            sudo iptables -t nat -A PREROUTING -p tcp --dport 80 -j REDIRECT --to-port ${{ steps.port.outputs.green_port }}
EOF

      - name: Rollback if Failed                                         # 실패 시: 롤백
        if: failure()
        run: |
          ssh -i ~/.ssh/deploy-key -o StrictHostKeyChecking=no ${{ secrets.GCE_USER }}@${{ steps.env.outputs.host }} << EOF
            sudo iptables -t nat -F
            sudo iptables -t nat -A PREROUTING -p tcp --dport 80 -j REDIRECT --to-port ${{ steps.port.outputs.old_port }}
EOF
```
</details>

<details>
<summary> Frontend용 CD YML </summary>

#### FE: 트리거되는 조건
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
```

#### FE: 환경 별 Build 파일 다운로드 후 Blue-Green 배포 방식으로 적용
```yaml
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
      - name: Determine Environment                                       # 적용 환경 확인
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

      - name: Determine Artifact Name                                    # 적용 환경에 맞는 Build 파일 확인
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

      - name: Download Artifact                                          # 적용 환경에 맞는 Build 파일 다운로드
        uses: actions/download-artifact@v3
        with:
          name: ${{ steps.artifact.outputs.artifact_name }}
          path: ./release

      - name: Upload and Deploy (FE)                                     # 환경에 Build 파일 업로드 및 배포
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
```
</details>


<details>
<summary> AI용 CD YML </summary>

#### AI: 트리거되는 조건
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
```

#### AI: 환경 별 Build 파일 다운로드 후 Blue-Green 배포 방식으로 적용
```yaml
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
      - name: Determine Environment                                       # 적용 환경 확인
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

      - name: Determine Artifact Name                                    # 적용 환경에 맞는 Build 파일 확인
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

      - name: Download Artifact                                          # 적용 환경에 맞는 Build 파일 다운로드
        uses: actions/download-artifact@v3
        with:
          name: ${{ steps.artifact.outputs.artifact_name }}
          path: ./release

      - name: Upload and Deploy (AI)                                     # 환경에 Build 파일 업로드 및 배포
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
```
</details>

---

#### Discord 알림 (공통)
```yaml
  notify:
    name: Discord Notification
    needs: deploy
    runs-on: ubuntu-latest
    if: always()
    steps:
      - name: Send Result to Discord
        run: |
          RESULT="배포 성공"
          if [ "${{ needs.deploy.result }}" != "success" ]; then
            RESULT="배포 실패"
          fi

          TARGET="${{ github.event.inputs.environment || 'develop' }}"
          curl -H "Content-Type: application/json" \
               -X POST \
               -d "{\"username\": \"GitHub Actions\", \"content\": \"[AI CD][$TARGET] $RESULT - ${{ github.repository }} @ ${{ github.sha }}\"}" \
               ${{ secrets.DISCORD_WEBHOOK_URL }}
```

<br>
