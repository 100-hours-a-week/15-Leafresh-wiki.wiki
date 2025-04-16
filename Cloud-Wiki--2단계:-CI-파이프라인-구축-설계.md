# ⚙️ CI 파이프라인 설계 문서

![CI 파이프라인 다이어그램](https://github.com/user-attachments/assets/fdadd571-9478-4e14-8031-94ecd660884c)

---

## 🧨 기존 빅뱅 배포의 문제점

1. **리포지토리 분리**
   - 현재 개발 스택별로 리포지토리가 따로 존재.
   - 추후 통합 테스트 시 연결 오류 발생 가능성 존재.

2. **수동 업로드**
   - 개발자가 직접 배포 작업을 해야 하므로 시간 소모가 큼.
   - 실수 가능성 증가.

3. **느린 오류 감지**
   - 오류 발견 시점이 실제 배포 이후인 경우가 많음.
   - 서비스에 직접 영향 → 긴급 롤백 등 대응 어려움.

4. **롤백 리스크**
   - 오류 발생 시 롤백 작업이 복잡하고 위험 부담이 큼.

5. **느린 피드백 반영**
   - 기능 개선 사이클이 느려짐.

---

## 🚀 CI/CD 도입 시 기대 효과

1. **배포 시간 단축**
   - 수작업 배포 대비 자동화된 배포는 시간 단축 효과 기대 (~% 추정 필요).

2. **자동화된 연동**
   - 각 repo에서 CD 요청 발생 시, central 레포의 `(스택명)-deploy.yml` 파일을 호출하여 자동 배포 수행.

3. **빌드 오류 조기 탐지**
   - CI 단계에서 테스트 및 커버리지 검사를 통해 문제 사전 발견 가능.

4. **무료 CI 사용**
   - 퍼블릭 레포지토리 기준으로 GitHub Actions 무료 사용 가능.

5. **알림 연동**
   - Discord Webhook을 이용하여 성공/실패 여부를 실시간 알림 전송.

---

## ✅ 테스트 항목

| 항목                | 설명                                                                 |
|---------------------|----------------------------------------------------------------------|
| 코드 정적 분석       | `flake8`, `pylint` 등을 활용한 문법 및 코드 스타일 검사              |
| 단위 테스트         | 함수, 클래스 단위의 테스트 수행 (예: `pytest`)                       |
| 통합 테스트         | 여러 컴포넌트가 통합되어 작동하는지 확인                             |
| 테스트 커버리지     | 코드 커버리지 95% 이상 유지 (`coverage.py`)                         |
| 종속성 검사         | `requirements.txt` 기반 의존성 확인 및 충돌 검사                      |
| 테스트 결과 리포트 | JUnit XML 형식 리포트 생성 및 GitHub Artifacts 업로드 확인           |
| 실패 알림          | 실패 시 Discord Webhook을 통한 실시간 알림                            |
| 성공 알림          | 성공 시 Discord Webhook을 통한 알림 전송                              |

---

## 🛠️ CI 구성 스크립트 (`ci_test.yaml`)

```yaml
on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]

jobs:
  build-and-test:
    name: Build + Test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.12'

      - name: Install test dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt
          pip install pytest

      - name: Run tests
        run: pytest --junitxml=test-results/results.xml

      - name: Upload test results
        uses: actions/upload-artifact@v4
        with:
          name: test-results
          path: test-results/

  coverage:
    name: Coverage
    runs-on: ubuntu-latest
    needs: build-and-test
    steps:
      - uses: actions/checkout@v3

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.12'

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt
          pip install coverage

      - name: Run coverage
        run: |
          coverage run -m pytest
          coverage xml
          coverage report --fail-under=95

      - name: Upload coverage report
        uses: actions/upload-artifact@v4
        with:
          name: coverage-report
          path: coverage.xml

  notify:
    name: Notify
    runs-on: ubuntu-latest
    needs: [build-and-test, coverage]
    steps:
      - name: Notify on Success
        env:
          DISCORD_WEBHOOK_URL: ${{ secrets.DISCORD_WEBHOOK_URL }}
        run: |
          curl -H "Content-Type: application/json" \
               -X POST \
               -d '{"content": "(스택)의 CI가 성공했습니다."}' \
               "$DISCORD_WEBHOOK_URL"

  fail-notify:
    name: Fail-Notify
    runs-on: ubuntu-latest
    needs: [build-and-test, coverage]
    if: failure()
    steps:
      - name: Notify on Failure
        env:
          DISCORD_WEBHOOK_URL: ${{ secrets.DISCORD_WEBHOOK_URL }}
        run: |
          curl -H "Content-Type: application/json" \
               -X POST \
               -d '{"content": "(스택)의 CI에 실패했습니다. Artifacts를 확인하세요."}' \
               "$DISCORD_WEBHOOK_URL"
