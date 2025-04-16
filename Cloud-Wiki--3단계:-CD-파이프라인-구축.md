## 🖼️ CD 파이프라인 흐름도


* Dev, Stage, Prod VPC를 생성했다고 가정함.
<br>

## 📄 CD 설계 설명서

### 🧰 배포 프로세스

> **GitHub Actions**  
> 퍼블릭 리포지토리 기준 무료 사용 가능.   
> GitHub 기반 프로젝트와의 연동이 매우 우수함.   
> 또한 별도의 프로그램 설치 없이 GitHub PR 또는 Push 시 자동으로 실행 가능함.   
> Marketplace에서 제공하는 플러그인이 많아 확장성이 높음.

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