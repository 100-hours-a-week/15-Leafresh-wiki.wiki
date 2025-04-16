## 🖼️ CD 파이프라인 다이어그램


* Dev, Stage, Prod VPC를 생성했다고 가정함.
<br>

## 📄 CD 설계 문서

### 🧰 선정한 CD Tool & 사유

> **GitHub Actions**  
> 퍼블릭 리포지토리 기준 무료 사용 가능.   
> GitHub 기반 프로젝트와의 연동이 매우 우수함.   
> 또한 별도의 프로그램 설치 없이 GitHub PR 또는 Push 시 자동으로 실행 가능함.   
> Marketplace에서 제공하는 플러그인이 많아 확장성이 높음.

---

### 🎯 우리가 생각한 CD의 필요성

#### 평가자 관점
- CI 도구를 실무 수준으로 구성 및 활용할 수 있는 역량 평가 가능
- 코드 변경 시 `build`, `lint`, `test` 등 단계별 통과 여부 자동 확인
- 배포 과정이 신속하고 자동화되어 있는지 확인 가능

#### 실무적 관점
- 코드가 에러를 발생하는지 빠르게 탐지 가능
- 서비스 규모가 커질수록 (MVP(v1) &rarr; v2 &rarr; v3) 코드 검증의 자동화 필요성 증가
- 빅뱅배포와 다르게 코드 통합이 신속하게 이루어져 업데이트 주기 단축
- PR 또는 Push 발생 시 자동 실행 → 버그 조기 탐지

---

### ❗ 기존 빅뱅 배포의 문제점

1. **리포지토리 분리**
   - 스택별 리포지토리로 인해 통합 테스트 시 연결 오류 발생 가능성

2. **수동 업로드**
   - 개발자가 직접 서버에 업로드 → 시간 소모 + 실수 가능성 증가

3. **느린 오류 감지**
   - 대부분의 오류가 배포 이후 발견되어 긴급 대응이 어려움

4. **느린 피드백 반영**
   - 기능 개선 및 배포 주기가 느림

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

### 🧾 테스트 항목 정리

| 항목 | 설명 | 실행 코드 |
|---------------------|--------------------------------------|-------------------------|
| 종속성 검사 | 의존성 충돌, 누락 확인 | `dependencies` |
| 코드 정적 분석 | 문법 및 스타일 검사 | `checkstyle` |
| 단위/통합 테스트 | JUnit 기반 테스트 | `test` |
| 테스트/커버리지 측정 & 기준 검증 | 커버리지 95% 이상일 시 통과 처리 | `jacocoTestReport` |
| 테스트 결과 리포트 | JUnit XML 형식 리포트 생성 및 GitHub Artifacts로 업로드 | `actions/upload-artifact@v3' 이용 |
| 실패 알림 | Discord Webhook으로 실패 시 알림 전송 | `curl` 이용 |
| 성공 알림 | Discord Webhook으로 성공 시 알림 전송 | `curl` 이용 |

<br>

## 🧱 CD 구성 스크립트 (`.github/workflow/be-cd.yml`)

### 📖 스크립트 부분 별 설명

#### DEV(또는 빅뱅 배포용 GCE)의 트리거 조건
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

#### DEV(또는 빅뱅 배포용 GCE)로 CD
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

---

#### STAGE와 PROD의 트리거 조건
```yaml
name: BE CD - S&P

on:
  workflow_dispatch:
    inputs:
      environment:
        description: '배포할 환경을 선택하세요 (stage 또는 prod)'
        required: true
        default: 'stage'
        type: choice
        options:
          - stage
          - prod
      version:
        description: '선택적 커밋 또는 태그 (미입력 시 최신 코드 사용)'
        required: false
```

---

#### STAGE와 PROD로 CD
```yaml
jobs:
  deploy:
    name: CD to ${{ github.event.inputs.environment | upper }} GCE
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v3
        with:
          ref: ${{ github.event.inputs.version || 'refs/heads/${{ github.event.inputs.environment }}' }}

      - name: Set SSH Key
        run: |
          if [ "${{ github.event.inputs.environment }}" == "stage" ]; then
            echo "${{ secrets.SSH_KEY_STAGE }}" > key.pem
          elif [ "${{ github.event.inputs.environment }}" == "prod" ]; then
            echo "${{ secrets.SSH_KEY_PROD }}" > key.pem
          fi
          chmod 600 key.pem

      - name: Deploy to ${{ github.event.inputs.environment }} GCE
        run: |
          if [ "${{ github.event.inputs.environment }}" == "stage" ]; then
            HOST=${{ secrets.STAGE_GCE_IP }}
          elif [ "${{ github.event.inputs.environment }}" == "prod" ]; then
            HOST=${{ secrets.PROD_GCE_IP }}
          fi

          scp -i key.pem -r ./backend user@$HOST:/home/user/backend
          ssh -i key.pem user@$HOST << 'EOF'
            cd /home/user/backend
            chmod +x ./gradlew
            ./gradlew build
            pkill -f 'java -jar' || true
            nohup java -jar ./build/libs/*.jar > app.log 2>&1 &
          EOF
```

---

#### CD 성공/실패 알림
```yaml
 notify:                                                        # job 수행 결과에 따른 Discord 알림 전송
    name: Discord Notification
    runs-on: ubuntu-latest
    needs: deploy
    if: always()

    steps:
      - name: Send Discord Notification
        run: |
          STATUS=${{ needs.deploy.result }}
          curl -H "Content-Type: application/json" \
               -X POST \
               -d '{
                 "username": "GitHub Actions",
                 "content": "[BE CD] '${{ github.event.inputs.environment }}' 환경 배포 결과: '"$STATUS"' - ${{ github.repository }} @ ${{ github.sha }}"
               }' \
               ${{ secrets.DISCORD_WEBHOOK_URL }}
```
