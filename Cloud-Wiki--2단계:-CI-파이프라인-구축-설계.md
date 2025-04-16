## 🖼️ CI 파이프라인 다이어그램

![CI 파이프라인 다이어그램](https://github.com/user-attachments/assets/fdadd571-9478-4e14-8031-94ecd660884c)
* FE, BE, AI, CL 레포지토리 모두 동일함
<br>

## 📄 CI 설계 문서

### 🧰 선정한 CI Tool & 사유

> **GitHub Actions**  
> 퍼블릭 리포지토리 기준 무료 사용 가능.   
> GitHub 기반 프로젝트와의 연동이 매우 우수함.   
> 또한 별도의 프로그램 설치 없이 GitHub PR 또는 Push 시 자동으로 실행 가능함.   
> Marketplace에서 제공하는 플러그인이 많아 확장성이 높음.

---

### 🎯 우리가 생각한 CI의 필요성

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

### 🚀 CI/CD 도입 시 기대 효과

1. **배포 시간 단축**
   - 수작업 배포 대비 시간 절감 (테스트 후 실제 감축 시간 기재)

2. **자동화된 연동**
   - 각 스택에서 CI 요청 발생 시 `(스택명)-ci.yml` 자동 실행

3. **빌드 오류 조기 탐지**
   - 테스트 및 커버리지 검사로 문제를 사전에 발견

4. **무료 CI 활용**
   - 퍼블릭 레포지토리의 경우 GitHub Actions 무료 사용 가능

5. **알림 연동**
   - Discord Webhook으로 성공/실패 알림 실시간 전송

---

### 🧾 테스트 항목 정리

| 항목                | 설명                                                                 |
|---------------------|----------------------------------------------------------------------|
| 종속성 검사         | `dependencies`를 이용한 의존성 충돌, 누락 확인                                 |
| 코드 정적 분석       | `checkstyle`을 이용한 문법 및 스타일 검사                   |
| 단위/통합 테스트         | JUnit 기반 테스트                            |
| 테스트/커버리지 측정 & 기준 검증    | 커버리지 95% 이상일 시 통과 처리                             |
| 테스트 결과 리포트 | JUnit XML 형식 리포트 생성 및 GitHub Artifacts로 업로드              |
| 실패 알림          | Discord Webhook으로 실패 시 알림 전송                               |
| 성공 알림          | Discord Webhook으로 성공 시 알림 전송                               |

<br>

## 🧱 CI 구성 스크립트 (`be-ci.yaml` 기준)

### 📖 스크립트 부분 별 설명

#### 트리거 조건
```yaml
name: BE CI

on:
  push:                                                        # dev 브랜치, feature 브랜치에 push한 경우
    branches: [ "dev", "feature/**" ]
  pull_request:                                                # dev 브랜치에만 PR 진행한 경우
    branches: [ "dev" ]
```


---

#### CI 진행 전 환경 구성
```yaml
jobs:
  test:
    name: Backend CI Pipeline
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: ./backend

    steps:
      - name: Checkout code                                    # 코드 체크아웃
        uses: actions/checkout@v3

      - name: Set up JDK 21                                    # JDK 21 버전 설치
        uses: actions/setup-java@v3
        with:
          distribution: 'oracle'     
          java-version: 21

      - name: Grant execute permission to Gradle               # Gradle 권한 부여
        run: chmod +x ./gradlew
```

---

#### 테스트 별 진행
```yaml
      - name: Checking dependencies                            # 종속성 검사
        run: ./gradlew dependencies

      - name: Running Checkstyle                               # 코드 정적 분석  
        run: ./gradlew checkstyleMain

      - name: Running tests with coverage w. threshold         # 테스트/커버리지 측정 & 기준 검증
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

      - name: Uploading test reports                            # 테스트 결과 리포트
        uses: actions/upload-artifact@v3
        with:
          name: be-test-report
          path: |
            build/reports/tests/test/
            build/reports/jacoco/test/html/

      - name: Notify (if failed)                                # 실패 알림
        if: failure()
        run: |
          curl -H "Content-Type: application/json" \
               -X POST \
               -d '{"username": "GitHub Actions", "content": "[BE CI] 테스트 실패 - ${{ github.repository }} @ ${{ github.sha }}"}' \
               ${{ secrets.DISCORD_WEBHOOK_URL }}

      - name: Notify (if successed)                             # 성공 알림
        if: success()
        run: |
          curl -H "Content-Type: application/json" \
               -X POST \
               -d '{"username": "GitHub Actions", "content": "[BE CI] 테스트 성공 - ${{ github.repository }} @ ${{ github.sha }}"}' \
               ${{ secrets.DISCORD_WEBHOOK_URL }}



