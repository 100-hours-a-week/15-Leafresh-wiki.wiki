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
| `github.sha` | 환경 변수 | sha 값, 어떤 커밋에 대해 실행했는 지 확인 |
| `job.status` | 환경 변수 | job 성공 여부, Discord 전송 시 성공/실패를 가르기 위해 사용 |
| `MISSED`, `COVERED`, `TOTAL`, `RATE` | 환경 변수 | BE CI에서 coverage를 계산하기 위한 환경 변수 |
| `TOTAL` | 환경 변수 | FE, AI CI에서 coverage를 계산하기 위한 환경 변수 |
| `COVERAGE_FILE` | 환경 변수 | AI CI에서 coverage report의 존재 여부를 확인하기 위한 환경 변수 |

---

### 🌴 브랜치 전략
| 브랜치명 | 사용 이유 | merge 전략 |
|---------------------|--------------------------------------|-------------------------|
| `feature` | 각 스택 별 기능 설계 시 사용 | `feature` &rarr; `develop` |
| `develop` | DEV 환경에 올릴 때 사용 | `develop` &rarr; `main`, 반드시 PR을 거친 후 적용 |
| `main` | MAIN 환경에 올릴 때 사용 | - |

<br>

## 🧱 CI 구성 스크립트

### ✔️ CI 시 진행되는 작업들
| 작업 이름 | 설명 | 사용 이유 |
|---|---|---|
|`Checkout`|코드를 레포지토리에서 복사|Github Actions Runner 환경에서 실행하기 위해|
|`Setup`|실행 환경을 구성|각 스택 별 기본 프로그램을 설치하기 위해|
|`Dependencies`|코드 실행에 필요한 dependencies 설치|복사한 코드를 실행하기 위해|
|`Lint`|코드 정적 분석|코드 스타일과 포맷을 점검하기 위해|
|`Test`|어플리케이션 동작 여부 확인|정상적으로 작동하는 지 확인하기 위해|
|`Coverage`|코드가 테스트를 통과한 정도|구조적으로 코드가 정상적으로 구성되었는지 확인하기 위해|
|`Build`|코드 빌드|배포 시 지연 시간을 단축하기 위해|
|`Upload Builds`|빌드 파일을 artiifacts로 업로드|CD 진행 시 빠르게 진행하기 위해|
|`Report`|테스트 결과를 artifacts로 업로드|CI 진행 시 발생한 문제점 확인을 위해|

---

### 📖 스크립트 부분 별 설명

<details>
  <summary> Backend용 CI YML </summary>

#### BE 트리거 조건
```yaml
name: BE CI

on:
  push:                                                        # dev 브랜치, feature 브랜치에 push한 경우
    branches: [ "dev", "feature/**" ]
  pull_request:                                                # dev 브랜치에만 PR 진행한 경우
    branches: [ "dev" ]
```


---

#### BE CI 진행 전 환경 구성
```yaml
jobs:
  test:
    name: Backend CI Pipeline
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: ./backend

    steps:
      - name: Checkout                                         # 코드 체크아웃
        uses: actions/checkout@v3

      - name: Setup (JDK 21)                                   # JDK 21 버전 설치
        uses: actions/setup-java@v3
        with:
          distribution: 'oracle'     
          java-version: 21

      - name: Grant execute permission to Gradle               # Gradle 권한 부여
        run: chmod +x ./gradlew
```

---

#### BE 테스트 별 진행
```yaml
      - name: Dependencies: Check                              # 종속성 검사
        run: ./gradlew dependencies

      - name: Lint: Running Checkstyle                         # 코드 정적 분석  
        run: ./gradlew checkstyleMain

      - name: Test / Coverage: Running w. threshold            # 테스트/커버리지 측정 & 기준 검증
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

      - name: Uploading test reports                            # 테스트 결과를 artifacts에 리포트
        uses: actions/upload-artifact@v3
        with:
          name: be-test-report
          path: |
            build/reports/tests/test/
            build/reports/jacoco/test/html/

      - name: Build                                             # 코드 빌드
        run: ./gradlew clean build -x test

      - name: Uploading Build Artifact                          # 빌드된 jar 파일을 artifacts에 업로드
        uses: actions/upload-artifact@v3
        with:
          name: be-build
          path: build/libs/*.jar

      - if: always()                                            # job 수행 결과에 따른 Discord 알림 전송
          run: |
            STATUS=${{ job.status }}
            curl -H "Content-Type: application/json" \
                 -X POST \
                 -d '{"username": "GitHub Actions", "content": "[BE CI] 테스트 성공 @ ${{ github.sha }}"}' \
                 ${{ secrets.DISCORD_WEBHOOK_URL }}
```
</details>


<details>
<summary> Frontend용 CI YML </summary>

#### FE 트리거 조건
```yaml
name: FE CI

on:
  push:                                                        # dev 브랜치, feature 브랜치에 push한 경우
    branches: [ "dev", "feature/**" ]
  pull_request:                                                # dev 브랜치에만 PR 진행한 경우
    branches: [ "dev" ]
```

---

#### FE CI 진행 전 환경 구성
```yaml
jobs:
  test:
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

---

#### FE 테스트 별 진행
```yaml
      - name: Lint: Running Checkstyle                         # 코드 정적 분석  
        run: npm run lint

      - name: Test / Coverage: Running Code Purity             # 테스트/커버리지 측정 & 기준 검증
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

      - name: Uploading test reports                            # 테스트 결과를 artifact에 리포트
        uses: actions/upload-artifact@v3
        with:
          name: fe-test-report
          path: coverage/

      - name: Build                                             # 코드 빌드
        run: npm run build

      - name: Uploading Build Artifact                          # 빌드된 파일을 artifact에 업로드
        uses: actions/upload-artifact@v3
        with:
          name: fe-build
          path: .next/

      - if: always()                                            # job 수행 결과에 따른 Discord 알림 전송
        name: Discord Notification
        run: |
          STATUS=${{ job.status }}
          curl -H "Content-Type: application/json" \
               -X POST \
               -d '{"username": "GitHub Actions", "content": "[FE CI] 테스트 성공 @ ${{ github.sha }}"}' \
               ${{ secrets.DISCORD_WEBHOOK_URL }}
```
</details>

<details>
<summary> AI용 CI YML </summary>
   
#### AI 트리거 조건
```yaml
name: AI CI

on:
  push:                                                        # dev 브랜치, feature 브랜치에 push한 경우
    branches: [ "dev", "feature/**" ]
  pull_request:                                                # dev 브랜치에만 PR 진행한 경우
    branches: [ "dev" ]
```

---

#### AI CI 진행 전 환경 구성
```yaml
jobs:
  test:
    name: AI CI Pipeline
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: ./ai

    steps:
      - name: Checkout                                         # 코드 체크아웃
        uses: actions/checkout@v3

      - name: Setup (python3)                                  # Python 3.12 버전 설치
        uses: actions/setup-python@v4
        with:
          python-version: "3.12"

      - name: Dependencies: Check                              # 종속성 검사
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt
          pip install pytest pytest-cov
```

---

#### AI 테스트 별 진행
```yaml
      - name: Lint: Running Checkstyle                         # 코드 정적 분석  
        run: |
          pip install flake8
          flake8 . --count --exit-zero --max-complexity=10 --max-line-length=127 --statistics

      - name: Test / Coverage: Running Code Purity             # 테스트/커버리지 측정 & 기준 검증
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

      - name: Uploading test reports                            # 테스트 결과 리포트
        uses: actions/upload-artifact@v3
        with:
          name: ai-test-report
          path: htmlcov/

      - name: Build                                             # py 파일을 컴파일
        run: python -m compileall ./app

      - name: Upload AI Build Artifact                          # 컴파일한 파일을 artifacts에 업로드
        uses: actions/upload-artifact@v3
        with:
          name: ai-build
          path: ./app/__pycache__/

      - if: always()                                            # job 수행 결과에 따른 Discord 알림 전송
        name: Discord Notification
        run: |
          STATUS=${{ job.status }}
          curl -H "Content-Type: application/json" \
               -X POST \
               -d '{"username": "GitHub Actions", "content": "[AI CI] 테스트 성공 @ ${{ github.sha }}"}' \
               ${{ secrets.DISCORD_WEBHOOK_URL }}
```
</details>

<br>

## ❓ 질문들

### Github Actions 관련 질문들

---

### GCP 관련 질문들

---

### CI jobs에 관한 질문들

---

### 브랜치 전략에 관한 질문들

---

### 