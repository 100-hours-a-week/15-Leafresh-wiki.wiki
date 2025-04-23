## 🖼️ CD 파이프
![andrea.jeon(전찬호)-leafresh-cd](https://github.com/user-attachments/assets/e1b81237-f319-4c14-adae-84134efc9eba)


<br>

---

## 🧰 선택한 CD tool: Github Actions
### 🔨 다른 CD tools과의 비교
| CD 툴 | 장점 | 단점 |
|---|---|---|
| **GitHub Actions** | - GitHub과 완벽 통합<br>- 설정 간단 | - 복잡한 파이프라인은 관리 어려움<br>- Kubernetes 등 외부 연동은 추가 설정 필요 |
| **Jenkins** | - 매우 유연하고 확장성 뛰어남<br>- 다양한 플러그인 존재<br>- 온프레미스에 적합 | - 초기 설정, 유지보수의 복잡성 등 러닝커브가 있음<br>- 플러그인 호환성 문제 발생 가능 |
| **GitLab CI/CD** | - Git과 완전히 통합된 DevOps 플랫폼<br>- 설정 간단<br>- 다양한 내장 기능 제공 | - GitHub 사용 시 부적합<br>- 일부 기능은 유료 |
| **ArgoCD** | - Kubernetes 환경에 최적화<br>- GitOps 기반으로 배포 신뢰성 높음<br>- 자동 동기화, 롤백 기능 탁월 | - CI 기능 없음<br>- Kubernetes 사용에 특화<br>- 러닝커브 있음 |


<br>

### ❓ Github Actions를 선택한 이유
1. CI와 동일한 tool    
  &rarr; 러닝 커브가 낮아 빠른 속도로 개발 가능.
2. Github Secrets를 활용한 변수 저장 및 활용    
  &rarr; Secrets에 GCE에 접근 가능한 SSH key를 저장하거나, Discord webhook url을 저장.    
  &rarr; 해당 워크플로우에서만 활용 가능하며, 코드 상에 작성하지 않아 보안성이 높음.
3. 비용 면에서의 이점     
  &rarr; Public Repo에서 실행하는 Actions는 무료로 사용 가능.    
  &rarr; 초기 빅뱅 배포 시 비용을 절약할 수 있음.


---

## 📄 CD 설계 설명서
### 🎯 선택한 배포 전략: Blue-Green 배포 / Continuous Delivery
#### 1. Delivery를 적용한 이유
- 자동으로 배포되는 설정보다, **수동으로 검증**을 받고 올리는 것이 안전할 것이라 판단함.   
  &rarr; v1에는 일부 기능이 적용되므로 수동검증 방식을 적용. 추후 고도화 진행 시 Deployment로 전환 가능.
- 서비스 오픈 후의 **피드백을 반영**하기 위해 개발 환경에서 확인하는 상황이 자주 발생할 것이라 가정함.   
  &rarr; 수작업 배포 시 발생하는 다운타임을 최소화 할 수 있음.
- **헬스 체크** 기능으로 실제 배포 전 작동 여부를 확인할 수 있음.    
  &rarr; 헬스 체크 통과 시에만 배포 환경에 설치, 운영 가능하도록 구성 가능.
- 단일 서버 환경에서도 **무중단 배포**를 진행할 수 있음.    
  &rarr; 친환경 챌린지 인증용 사진을 24시간 언제든 받고 AI 서버에서 평가해야 하는 프로젝트 특성상,        
    한 번 다운 발생 시 인증을 하기 어려워 유저가 이탈할 가능성이 있음.    
  &rarr; CD를 도입함으로써 얻는 만족감과 신뢰도가 높을 것이라 판단함.

#### 2. Blue-Green 배포 조건 및 진행 순서
- 현재 사용자가 연결되어 있는 서버를 Blue, 업데이트된 서버를 Green이라 명칭함.
  - 현재 구동 중인 서버는 `blue(이름 변경 가능)`이라는 디렉토리 내에서 구동 중임.
1. CI까지 통과한 경우, 각 환경에 맞는 빌드 파일을 같은 GCE 환경에 다운로드.
2. `green(이름 변경 가능)`이라는 명칭의 디렉토리에 빌드 파일을 설치.
3. `green` 디렉토리의 헬스 체크 진행.
4. 헬스 체크를 통과한 경우, 기존에 배포되던 도메인의 링크를 Green으로 전환함. 
5. 서비스를 재시작해 변경 사항 적용.

#### 3. Blue-Green 헬스 체크 & 롤백 테스트
**헬스 체크**    
- `curl http://localhost:8082/health` 명령어를 5회동안 반복.
- 성공 시 포트를 8082로 변경.

**롤백**    
- 포트를 8081로 변경 후, iptables로 REDIRECT 명령어 적용.
- [1단계 빅뱅 배포](https://github.com/100-hours-a-week/15-Leafresh-wiki/wiki/Cloud-Wiki--1%EB%8B%A8%EA%B3%84:-Big-Bang-%EB%B0%A9%EC%8B%9D-%EC%88%98%EC%9E%91%EC%97%85-%EB%B0%B0%ED%8F%AC-%EC%84%A4%EA%B3%84#%EC%88%98%EB%8F%99-%EB%A1%A4%EB%B0%B1-%EC%A0%84%EB%9E%B5)에 기재된 롤백 전략을 스크립트화 하여 적용
```bash
# 1단계 빅뱅 배포 wiki - 롤백 전략 중 일부 발췌
kill $(lsof -t -i:8082) || true

# CD yml에서 일부 발췌
sudo iptables -t nat -A PREROUTING -p tcp --dport 80 -j REDIRECT --to-port ${{ steps.port.outputs.old_port }}
```

#### 4. Blue-Green 배포 적용 시 장단점
|유형|설명|
|--|--|
|장점|- 빠른 롤백이 가능해, 장애 대응 상황에서 링크 변환 만으로 짧은 시간 내에 복구 가능함. <br> - 단일 운영 서버로, 비용 절감 가능.|
|단점|- 단일 VM의 스토리지 크키가 기존 크기 대비 2배. <br> - 포트 포워딩 및 프록시를 관리해야 함. **&rarr; Nginx로 해결 가능.**|

<br>

### 🧰 빅뱅 배포 프로세스의 변화
| 항목 | CD 도입 전 | CD 도입 후 |
|---|---|---|
| **테스트** | 로컬 환경에서 테스트 | 자동화된 린트, 단위/통합 테스트 수행 |
| **빌드** | 로컬 환경에서 빌드 | Github Actions Runner 서버에서 자동 빌드 |
| **배포 방식** | scp, ssh 명령어를 이용한 직접 배포 | yml 배포 스크립트를 활용한 자동 배포 |
| **배포 환경** | 단일 운영 환경 | DEV → PROD 등 다중 환경 분리 |
| **롤백 방식** | 수동 복구, 재배포 필요 | 자동 롤백, 이전 버전 재배포 가능 |
| **배포 안정성** | 수동 확인, 오류 발생 시 대응 어려움 | 헬스체크 기반 자동 확인 및 오류 감지 |
| **속도 및 효율** | 사람이 실수할 가능성 농후함 | 빠르고 안정적, 재현 가능 |

<br>

### 🔒 환경 변수 & Secrets

| 이름 | 종류 | 사용 이유 |
| -- | -- | -- |
|`GCE_SSH_KEY` | secrets | GCE 서버에 접속하기 위한 개인 키|
|`GCE_USER` | secrets | SSH 접속 사용자 이름|
|`DISCORD_WEBHOOK_URL` |secrets| Discord Webhook 주소|
|`GCE_DEV_HOST_BE`, `GCE_PROD_HOST_BE` | 환경 변수 | BE용 DEV, PROD 인스턴스 IP 주소|
|`GCE_DEV_HOST_FE`, `GCE_PROD_HOST_FE` | 환경 변수 | FE용 DEV, PROD 인스턴스 IP 주소|
|`GCE_DEV_HOST_AI`, `GCE_PROD_HOST_AI` | 환경 변수 | AI용 DEV, PROD 인스턴스 IP 주소|
|`pm2` | 환경변수 | FE 서버(Node.js) 구동을 위한 프로세스 매니저 (npm run start 유지용)|
|`GREN_DIR`, `BLUE_DIR`, `LIVE_LINK` | 환경변수 | GREEN 서버 디렉토리 경로, BLUE 서버 디렉토리 경로, <br>현재 운영 버전의 심볼릭 링크 경로, 현재 운영 버전의 실제 링크 경로 |

<br>

---

## 💥 발생할 수 있는 문제점과 해결볍

### 🫨 사이드 이펙트 설명 및 해결 방법
|상황|설명|해결볍|
|--|--|--|
|DB 마이그레이션 오류|스키마 변경 후, 삭제된 컬럼을 여전히 참조하는 등의 충돌 발생|Green으로 트래픽을 전송하여 테스트 후 적용|
|세션/캐시 호환 문제|배포 전후 세션 구조가 달라져 사용자 로그인이 풀림|Green 배포쪽에만 새로운 세션/캐시 적용|
|비호환 API 변경|프론트와 백엔드 버전 불일치로 API 호출 실패|API 버저닝 도입|

<br>

### 😱 성능 실패 설명 및 해결 방법
|유형|예시|해결볍|
|--|--|--|
|DB 쿼리 최적화 실패|비효율적인 조인이나 인덱스 누락으로 느려짐|Green에서 새 쿼리 테스트, APM 적용|
|스레드 블로킹|동시 요청이 몰리면 블로킹으로 성능 저하|병렬 부하 테스트를 진행|
|CPU 과다 사용|불필요한 객체 생성, 또는 루프 현상|CPU 사용량과 코드를 분석해 문제점 발견 및 수정|

<br>

---

## 🧱 CD 파이프라인 구성
### 🔔 트리거 조건
> - 전제 조건: CI가 **완료**된 후 CD가 진행된다.

|환경|설명|
|--|--|
|**DEV**|`developer` 브랜치에 `PR 또는 Push`될 때 **자동**으로 배포됨|
|**PROD**|`main` 브랜치에 `PR`될 때 **수동**으로 (개발자가 코드 확인 후 승인) 배포됨|

<br>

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
        description: 'Target environment to deploy (Click prod to proceed)'
        required: true
        type: choice
        options:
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
          elif [[ "$TARGET" == "prod" ]]; then
            echo "host=${{ secrets.GCE_PROD_HOST_BE }}" >> $GITHUB_OUTPUT
          else
            echo "Unknown environment: $TARGET"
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
          for i in {1..5}; do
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
        description: 'Target environment to deploy (Click prod to proceed)'
        required: true
        type: choice
        options:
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
        description: 'Target environment to deploy (Click prod to proceed)'
        required: true
        type: choice
        options:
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

### 🚶 향후 개선 방향
> - 빅뱅 배포 이후 전자동 배포 파이프라인을 작성함.

```
[PR or Push]
     ↓
[CI: Lint + Build]
     ↓
[CD: Install Builds & **start.sh (설치 자동화)**]
     ↓
[Health Check: curl]    →    (if fail) [RollBack: port 변경 (8082 → 8081)]    →    [알림 전송: Discord]
     ↓ (if success)
[버전 변경: port 변경 (8082)]
     ↓
[알림 전송: Discord]
```