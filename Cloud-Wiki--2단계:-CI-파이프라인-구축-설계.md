## 🖼️ CI 파이프라인 다이어그램

![CI 파이프라인 다이어그램](https://github.com/user-attachments/assets/fdadd571-9478-4e14-8031-94ecd660884c)
* FE, BE, AI, CL 레포지토리 모두 동일함
<br>

## 📄 CI 설계 문서

### 🧰 선정한 CI Tool & 사유

> **GitHub Actions**  
> 퍼블릭 리포지토리 기준 무료 사용 가능.   
> GitHub 기반 프로젝트와의 연동이 매우 우수하여, 현재 BE, FE 등 각 스택별로 나눠져 있는 현 상황에서 사용하기 적합하다고 판단함.   
> 또한 별도의 프로그램 설치 없이 GitHub PR 또는 Push 시 자동으로 실행 가능함.   
> Marketplace에서 제공하는 플러그인이 많아 확장성이 높음.

---

### ⚔️ 다른 CI tools과의 차별점
| 항목 | GitHub Actions | Jenkins | GitLab CI/CD |
|-----|-----|-----|-----|
| 설치 필요 여부 | GitHub에 내장 | 직접 설치 및 서버 관리 필요 | GitLab에 기본 포함 |
| 러너 관리 | 기본 러너 제공, 셀프호스트 가능 | 셀프호스트 필수 | 기본 러너 제공, 셀프호스트 가능 |
| 워크플로우 정의 | YAML 기반, 직관적 구성 | Groovy 기반 | YAML 기반 |
| 마켓플레이스 존재 | GitHub Actions Marketplace 존재 | 직접 스크립트/플러그인 작성 필요 | 일부 템플릿 존재하지만 제한적 |
| GitHub 연동성 | GitHub 완전 통합 | 웹훅 설정 필요 | 웹훅 설정 필요 |
| 퍼블릭 저장소 비용 | 무료 | 인프라에 따라 비용 발생  | 무료 |
| CI/CD 설정 난이도 | 쉬움 | 복잡함 | 쉬움 |

---

### 🎯 우리가 생각한 CI의 필요성

#### 평가자 관점
- CI 도구를 실무 수준으로 구성 및 활용할 수 있는 역량 평가 가능
- 코드 변경 시 `build`, `lint`, `test` 등 단계별 통과 여부 자동 확인
- 배포 과정이 신속하고 자동화되어 있는지 확인 가능

#### 실무적 관점
- 코드가 에러를 발생하는지 빠르게 탐지 가능
- 서비스 규모가 커질수록 (MVP(v1) &rarr; v2 &rarr; v3) 코드 검증의 자동화 필요성 증가
- CI를 사용함으로써 코드 통합 및 확인이 신속하게 이루어짐 &rarr; 업데이트 주기 단축
- PR 또는 Push 발생 시 자동 실행 → 버그 조기 탐지

---

### 🚀 빅뱅 배포 방식에서 CI 도입 시 기대 효과

1. **배포 시간 단축**
   - 빅뱅 배포 때의 수작업 배포 대비 시간 절감

2. **자동화된 연동**
   - 각 스택에서 CI 요청 발생 시 `(스택명)-ci.yml` 자동 실행되며, 각 서버마다 병렬로 배포 가능

3. **빌드 오류 조기 탐지**
   - 테스트 및 커버리지 검사로 코드 품질 저하 위험을 낮춤

4. **무료 CI 활용**
   - 퍼블릭 레포지토리의 경우 GitHub Actions 무료 사용 가능

5. **알림 연동**
   - Discord Webhook으로 성공/실패 알림 실시간 전송

---

### 🔒 환경 변수 & Secrets
| 이름 | 종류 | 사용 이유 |
|---------------------|--------------------------------------|-------------------------|
| `DISCORD_WEBHOOK_URL` | secrets | Discord를 이용한 CI 성공/실패 여부 알람 |
| `github_ref, github_base_ref` | 환경 변수 | 브랜치 조건 판별용 |
| `github_repository` | 환경 변수 |  메시지에서 리포지토리 표기용 |
| `github_workspace` | 환경 변수 | CI 실행 경로 |
| `github.sha` | 환경 변수 | sha 값, 어떤 커밋에 대해 실행했는 지 확인 |
| `job.status` | 환경 변수 | job 성공 여부, Discord 전송 시 성공/실패를 가르기 위해 사용 |
| `MISSED`, `COVERED`, `TOTAL`, `RATE` | 환경 변수 | BE CI에서 coverage를 계산하기 위한 환경 변수 |
| `TOTAL` | 환경 변수 | FE, AI CI에서 coverage를 계산하기 위한 환경 변수 |
| `COVERAGE_FILE` | 환경 변수 | AI CI에서 coverage report의 존재 여부를 확인하기 위한 환경 변수 |

---

### 🌴 브랜치 전략

#### 다이어그램
![image](https://github.com/user-attachments/assets/e6e6488c-c4d9-4b8d-bca0-b718be76b169)

---

#### 설명
| 브랜치명 | 사용 이유 | merge 전략 |
|---------------------|--------------------------------------|-------------------------|
| `feature` | 각 스택 별 기능 설계 시 사용 | `feature` &rarr; `develop` |
| `develop` | DEV 환경에 올릴 때 사용 | `develop` &rarr; `stage` |
| `bug` | stage 환경에서 발생한 오류 수정 | `bug` &rarr; `stage` |
| `stage` | PROD 환경에 릴리즈 하기 전 실제와 유사한 네트워크에서 테스트하기 위해 사용 | `stage` &rarr; `main`, 반드시 PR을 거친 후 적용 |
| `hotfix` | PROD 환경에서 심각한 오류가 발생했을 때 사용 | `hotfix` &rarr; `main`, 반드시 PR을 거친 후 적용 |
| `main` | PROD 환경에 올릴 때 사용 | - |

<br>

## 🧱 CI 구성 스크립트

### ✔️ CI 시 진행되는 작업들
| 작업 이름 | 설명 | 사용 이유 | 환경 별 분류 |
|---|---|---|---|
|`Checkout`|코드를 레포지토리에서 복사|Github Actions Runner 환경에서 실행하기 위해|`전체`|
|`Setup`|실행 환경을 구성|각 스택 별 기본 프로그램을 설치하기 위해|`전체`|
|`Dependencies`|코드 실행에 필요한 dependencies 설치|복사한 코드를 실행하기 위해|`전체`|
|`Lint`|코드 정적 분석|코드 스타일과 포맷을 점검하기 위해|`DEV`|
|`Unit Test`|어플리케이션 동작 여부 확인|정상적으로 작동하는 지 확인하기 위해|`STAGE`|
|`Coverage`|코드가 테스트를 통과한 정도|구조적으로 코드가 정상적으로 구성되었는지 확인하기 위해|`STAGE`|
|`Coverage Report`|테스트 결과를 artifacts로 업로드|CI 진행 시 발생한 문제점 확인을 위해|`STAGE`|
|`Integration Test`|어플리케이션 동작 여부 확인|정상적으로 작동하는 지 확인하기 위해|`PROD`|
|`Build`|코드 빌드|배포 시 지연 시간을 단축하기 위해|`PROD`|
|`Upload Builds`|빌드 파일을 artiifacts로 업로드|CD 진행 시 빠르게 진행하기 위해|`PROD`|

---

### 📖 스크립트 부분 별 설명

#### 트리거 조건
```yaml
name: (각 스택 이름) CI

on:                                                            # CI 파일이 작동하는 조건: PR / push
  push:
    branches: [ "develop", "stage", "main" ]
  pull_request:
    branches: [ "develop", "stage", "main" ]
```


---

<details>
  <summary> Backend용 CI YML </summary>

#### BE CI 진행 전 환경 구성: checkout, JDK 21 설치, gradlew 권한 설정, 종속성 검사
```yaml
jobs:
  common-checks:
    name: Common Setup & Dependency Check
    runs-on: ubuntu-latest
    outputs:
      workspace: ${{ steps.set-output.outputs.workspace }}
    defaults:
      run:
        working-directory: ./backend
    steps:
      - uses: actions/checkout@v3

      - name: Set up JDK 21
        uses: actions/setup-java@v3
        with:
          distribution: 'oracle'
          java-version: 21

      - name: Grant Gradle permission
        run: chmod +x ./gradlew

      - name: Checking dependencies
        run: ./gradlew dependencies

      - name: Define workspace
        id: set-output
        run: echo "workspace=${GITHUB_WORKSPACE}/backend" >> $GITHUB_OUTPUT
```

#### BE DEV - PR or Push: Lint
```yaml
  lint:
    name: Lint Check (develop only)
    if: github.ref == 'refs/heads/develop' || github.base_ref == 'develop'
    needs: common-checks
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: ./backend
    steps:
      - name: Running Checkstyle
        run: ./gradlew checkstyleMain
```

#### BE STAGE - PR or Push: Unit Test + Coverage
```yaml
  test-coverage:
    name: Unit Test & Coverage (stage only)
    if: github.ref == 'refs/heads/stage' || github.base_ref == 'stage'
    needs: common-checks
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: ./backend
    steps:
      - name: Run tests with coverage and threshold
        run: |
          ./gradlew test jacocoTestReport

          MISSED=$(grep -oPm1 "(?<=missed=\")\d+" build/reports/jacoco/test/jacocoTestReport.xml)
          COVERED=$(grep -oPm1 "(?<=covered=\")\d+" build/reports/jacoco/test/jacocoTestReport.xml)
          TOTAL=$((MISSED + COVERED))
          RATE=$(echo "scale=2; 100 * $COVERED / $TOTAL" | bc)
          echo "Test coverage: $RATE%"

          if (( $(echo "$RATE < 95" | bc -l) )); then
            echo "Coverage $RATE% is below the required 95% threshold"
            exit 1
          fi

      - name: Upload test reports
        uses: actions/upload-artifact@v3
        with:
          name: be-test-report
          path: |
            build/reports/tests/test/
            build/reports/jacoco/test/html/
```

#### BE PROD - PR: Integration Test
```yaml
  integration-test:
    name: Integration Test (main only PR)
    if: github.base_ref == 'main' && github.event_name == 'pull_request'
    needs: common-checks
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: ./backend
    steps:
      - name: Run integration tests
        run: ./gradlew integrationTest
```

#### BE: Build
```yaml
  build-dev:
    name: Build (develop only)
    if: github.ref == 'refs/heads/develop' || github.base_ref == 'develop'
    needs: [common-checks, lint]
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: ./backend
    steps:
      - name: Build
        run: ./gradlew build
      - name: Upload Build Artifact
        uses: actions/upload-artifact@v3
        with:
          name: be-build-dev
          path: build/libs/

  build-stage:
    name: Build (stage only)
    if: github.ref == 'refs/heads/stage' || github.base_ref == 'stage'
    needs: [common-checks, test-coverage]
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: ./backend
    steps:
      - name: Build
        run: ./gradlew build
      - name: Upload Build Artifact
        uses: actions/upload-artifact@v3
        with:
          name: be-build-stage
          path: build/libs/

  build-prod:
    name: Build (main only PR)
    if: github.base_ref == 'main' && github.event_name == 'pull_request'
    needs: [common-checks, integration-test]
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: ./backend
    steps:
      - name: Build
        run: ./gradlew build
      - name: Upload Build Artifact
        uses: actions/upload-artifact@v3
        with:
          name: be-build-prod
          path: build/libs/
```
</details>


<details>
<summary> Frontend용 CI YML </summary>

#### FE CI 진행 전 환경 구성: checkout, Nodejs 22 설치, 종속성 검사
```yaml
jobs:
  common-checks:
    name: Frontend CI Pipeline
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: ./frontend

    steps:
      - name: Checkout                                         # 코드 체크아웃
        uses: actions/checkout@v3

      - name: Setup (Node.js)                                  # Node.js 22 버전 설치
        uses: actions/setup-node@v3
        with:
          node-version: '22'

      - name: Dependencies: Check                              # 종속성 검사
        run: npm ci
```

#### FE DEV - PR or Push: Lint
```yaml
  lint:
    name: Lint (develop only)
    if: github.ref == 'refs/heads/develop' || github.base_ref == 'develop'
    needs: common-checks
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: ./frontend
    steps:
      - name: Run ESLint
        run: npm run lint
```

#### FE STAGE - PR or Push: Unit Test + Coverage + report
```yaml
  test-coverage:
    name: Unit Test & Coverage (stage only)
    if: github.ref == 'refs/heads/stage' || github.base_ref == 'stage'
    needs: common-checks
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: ./frontend
    steps:
      - name: Run tests with coverage and threshold
        run: |
          npm run test -- --coverage --watchAll=false

          COVERAGE_FILE=coverage/lcov-report/index.html
          if [ ! -f "$COVERAGE_FILE" ]; then
            echo "Coverage report not found!"
            exit 1
          fi

          TOTAL=$(grep -A 1 "All files" coverage/lcov-report/index.html | grep -Eo '[0-9]+(?=%)' | head -n 1)
          echo "Test coverage: $TOTAL%"

          if [ "$TOTAL" -lt 95 ]; then
            echo "Coverage $TOTAL% is below the required 95% threshold"
            exit 1
          fi

      - name: Upload test reports
        uses: actions/upload-artifact@v3
        with:
          name: fe-test-report
          path: coverage/
```

#### FE PROD - PR: Integration Test
```yaml
  integration-test:
    name: Integration Test (main only PR)
    if: github.base_ref == 'main' && github.event_name == 'pull_request'
    needs: common-checks
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: ./frontend
    steps:
      - name: Integration Test Placeholder
        run: echo "Run integration tests here..."
```

#### FE: Build
```yaml
  build-dev:
    name: Build (develop only)
    if: github.ref == 'refs/heads/develop' || github.base_ref == 'develop'
    needs: [common-checks, lint]
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: ./frontend
    steps:
      - name: Build
        run: npm run build
      - name: Upload Build Artifact
        uses: actions/upload-artifact@v3
        with:
          name: fe-build-dev
          path: .next/

  build-stage:
    name: Build (stage only)
    if: github.ref == 'refs/heads/stage' || github.base_ref == 'stage'
    needs: [common-checks, test-coverage]
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: ./frontend
    steps:
      - name: Build
        run: npm run build
      - name: Upload Build Artifact
        uses: actions/upload-artifact@v3
        with:
          name: fe-build-stage
          path: .next/

  build-prod:
    name: Build (main only PR)
    if: github.base_ref == 'main' && github.event_name == 'pull_request'
    needs: [common-checks, integration-test]
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: ./frontend
    steps:
      - name: Build
        run: npm run build
      - name: Upload Build Artifact
        uses: actions/upload-artifact@v3
        with:
          name: fe-build-prod
          path: .next/
```
</details>

<details>
<summary> AI용 CI YML </summary>

#### AI CI 진행 전 환경 구성: checkout, Python 3.12 설치, 종속성 검사
```yaml
jobs:
  common-checks:
    name: Common Setup & Dependency Check
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: ./ai
    steps:
      - uses: actions/checkout@v3

      - name: Setup Python 3.12
        uses: actions/setup-python@v4
        with:
          python-version: "3.12"

      - name: Install Dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt
          pip install pytest pytest-cov flake8
```

#### AI DEV - PR or Push: Lint
```yaml
  lint:
    name: Lint (develop only)
    if: github.ref == 'refs/heads/develop' || github.base_ref == 'develop'
    needs: common-checks
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: ./ai
    steps:
      - name: Run Flake8
        run: |
          flake8 . --count --exit-zero --max-complexity=10 --max-line-length=127 --statistics
```

#### AI STAGE - PR or Push: Unit Test + Coverage
```yaml
  test-coverage:
    name: Unit Test & Coverage (stage only)
    if: github.ref == 'refs/heads/stage' || github.base_ref == 'stage'
    needs: common-checks
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: ./ai
    steps:
      - name: Run pytest with coverage
        run: |
          pytest --cov=./ --cov-report=html

          COVERAGE_FILE=htmlcov/index.html
          if [ ! -f "$COVERAGE_FILE" ]; then
            echo "Coverage report not found!"
            exit 1
          fi

          TOTAL=$(grep -oP '>\d+%' htmlcov/index.html | grep -oP '\d+' | head -n 1)
          echo "Test coverage: $TOTAL%"

          if [ "$TOTAL" -lt 95 ]; then
            echo "Coverage $TOTAL% is below the required 95% threshold"
            exit 1
          fi

      - name: Upload coverage report
        uses: actions/upload-artifact@v3
        with:
          name: ai-test-report
          path: htmlcov/
```

#### AI PROD - PR: Integration Test
```yaml
  integration-test:
    name: Integration Test (main only PR)
    if: github.base_ref == 'main' && github.event_name == 'pull_request'
    needs: common-checks
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: ./ai
    steps:
      - name: Integration Test Placeholder
        run: echo "Run integration tests here..."

  build:
    name: Build (main only PR)
    if: github.base_ref == 'main' && github.event_name == 'pull_request'
    needs: [common-checks, integration-test]
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: ./ai
    steps:
      - name: Compile Python Files
        run: python -m compileall ./app

      - name: Upload Build Artifact
        uses: actions/upload-artifact@v3
        with:
          name: ai-build
          path: ./app/__pycache__/
```

#### AI: Build
```yaml
  build-dev:
    name: Build (develop only)
    if: github.ref == 'refs/heads/develop' || github.base_ref == 'develop'
    needs: [common-checks, lint]
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: ./ai
    steps:
      - name: Compile Python
        run: python -m compileall ./app
      - name: Upload
        uses: actions/upload-artifact@v3
        with:
          name: ai-build-dev
          path: ./app/__pycache__/

  build-stage:
    name: Build (stage only)
    if: github.ref == 'refs/heads/stage' || github.base_ref == 'stage'
    needs: [common-checks, test-coverage]
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: ./ai
    steps:
      - name: Compile Python
        run: python -m compileall ./app
      - name: Upload
        uses: actions/upload-artifact@v3
        with:
          name: ai-build-stage
          path: ./app/__pycache__/

  build-prod:
    name: Build (main only PR)
    if: github.base_ref == 'main' && github.event_name == 'pull_request'
    needs: [common-checks, integration-test]
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: ./ai
    steps:
      - name: Compile Python
        run: python -m compileall ./app
      - name: Upload
        uses: actions/upload-artifact@v3
        with:
          name: ai-build-prod
          path: ./app/__pycache__/
```
</details>

---

#### 진행 결과 알림: Discord
```yaml
  notify:
    name: Discord Notification
  needs: [
    common-checks, lint, test-coverage, integration-test,
    build-dev, build-stage, build-prod
  ]
    runs-on: ubuntu-latest
    if: always()
    steps:
      - name: Generate Discord Message
        id: result
        run: |
          RESULT="CI 성공"
          FAILED_JOBS=()

          for job in common-checks lint test-coverage integration-build; do
            STATUS="${{ needs[$job].result }}"
            if [ "$STATUS" != "success" ] && [ "$STATUS" != "skipped" ]; then
              FAILED_JOBS+=("$job")
            fi
          done

          if [ ${#FAILED_JOBS[@]} -gt 0 ]; then
            RESULT="CI 실패: ${FAILED_JOBS[*]}"
          fi

          echo "message=$RESULT" >> $GITHUB_OUTPUT

      - name: Send CI result to Discord
        run: |
          curl -H "Content-Type: application/json" \
               -X POST \
               -d "{\"username\": \"GitHub Actions\", \"content\": \"[BE CI] ${{ steps.result.outputs.message }} - ${{ github.repository }} @ ${{ github.sha }}\"}" \
               ${{ secrets.DISCORD_WEBHOOK_URL }}
```