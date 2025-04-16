## 🖼️ CD 파이프라인 흐름도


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

### 🎯 선택한 배포 전략

#### 평가자 관점
- CI 도구를 실무 수준으로 구성 및 활용할 수 있는 역량 평가 가능
- 코드 변경 시 `build`, `lint`, `test` 등 단계별 통과 여부 자동 확인
- 배포 과정이 신속하고 자동화되어 있는지 확인 가능

---

### 🚀 CD 도입 시 기대 효과

1. **배포 시간 단축**
   - 수작업 배포 대비 시간 절감 (테스트 후 실제 감축 시간 기재)

2. **자동화된 연동**
   - 각 스택에서 CI 요청 발생 시 `(스택명)-cd.yml` 자동 실행

3. **빌드 오류 조기 탐지**
   - 테스트 및 커버리지 검사로 문제를 사전에 발견

4. **무료 CD 활용**
   - 퍼블릭 레포지토리의 경우 GitHub Actions 무료 사용 가능

5. **알림 연동**
   - Discord Webhook으로 성공/실패 알림 실시간 전송

---

### 🔒 환경 변수 & Secrets

| 이름 | 종류 | 사용 이유 |
| -- | -- | -- |
|SSH_KEY_DEV | secrets | GCE 서버에 접속하기 위한 개인 키|
|DEV_GCE_IP | secrets | GCE 인스턴스의 접속 IP 주소|
|pm2 | 환경변수 | FE 서버(Node.js) 구동을 위한 프로세스 매니저 (npm run start 유지용)|
|venv | 환경변수 | AI 앱(FastAPI)에서 Python 가상 환경 구성 및 패키지 설치에 사용|
|PORT=8000 | 환경변수 | AI 앱이 바인딩할 포트 (FastAPI의 기본 실행 포트)|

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

#### step 별 CD
```yaml
    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Setup SSH
        run: |
          echo "${{ secrets.SSH_KEY_DEV }}" > key.pem
          chmod 600 key.pem

      - name: Deploy to DEV GCE
        run: |
          scp -i key.pem -r ./backend user@${{ secrets.DEV_GCE_IP }}:/home/user/backend
          ssh -i key.pem user@${{ secrets.DEV_GCE_IP }} << 'EOF'
            cd /home/user/backend
            chmod +x ./gradlew
            ./gradlew build
            pkill -f 'java -jar' || true
            nohup java -jar ./build/libs/*.jar > app.log 2>&1 &
          EOF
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

#### step 별 CD
```yaml
    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Setup SSH
        run: |
          echo "${{ secrets.SSH_KEY_DEV }}" > key.pem
          chmod 600 key.pem

      - name: Deploy to DEV GCE
        run: |
          scp -i key.pem -r ./frontend user@${{ secrets.DEV_GCE_IP }}:/home/user/frontend
          ssh -i key.pem user@${{ secrets.DEV_GCE_IP }} << 'EOF'
            cd /home/user/frontend
            npm ci
            npm run build
            pm2 delete frontend || true
            pm2 start npm --name frontend -- start
          EOF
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

#### step 별 CD
```yaml
    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Setup SSH
        run: |
          echo "${{ secrets.SSH_KEY_DEV }}" > key.pem
          chmod 600 key.pem

      - name: Deploy to DEV GCE
        run: |
          scp -i key.pem -r ./ai user@${{ secrets.DEV_GCE_IP }}:/home/user/ai
          ssh -i key.pem user@${{ secrets.DEV_GCE_IP }} << 'EOF'
            cd /home/user/ai
            python3 -m venv venv
            source venv/bin/activate
            pip install --upgrade pip
            pip install -r requirements.txt
            pkill -f 'uvicorn main:app' || true
            nohup uvicorn main:app --host 0.0.0.0 --port 8000 > app.log 2>&1 &
          EOF
```
</details>