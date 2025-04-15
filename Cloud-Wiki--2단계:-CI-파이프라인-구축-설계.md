## CI 파이프라인 다이어그램
![Untitled Diagram](https://github.com/user-attachments/assets/fdadd571-9478-4e14-8031-94ecd660884c)




## 설계 문서

### 빅뱅 배포 시 단점
1. 현재 개발 스택 별 repo가 별개로 존재함.
&rarr; 추후 테스트 시 연결 오류 발생 가능.
2. 개발자가 직접 업로드해야 함.
&rarr; 시간을 비효율적으로 활용하게 됨.
3. 오류 감지 시점이 CI/CD를 적용한 시점보다 현저히 늦어짐.
&rarr; 이미 서비스를 오픈했을 경우 다시 수동 배포를 하기까지 손실이 커짐.
4. 롤백 처리하기 위험함.
&rarr; 치명적인 오류가 발생한 경우 롤백을 진행해야 하지만, 복잡하고 위험성이 커짐.
5. 피드백을 적용하기까지의 시간이 소요됨.
&rarr; 기능의 개선 속도가 늦어짐.



### 사용 시 이점(도입 시 기대되는 이점)
1. 수작업 배포 시 소요되는 ()시간보다 ~% 낮아진 ()시간으로 해결 가능할 것으로 추정됨.   
2. 각 repo에서 cd 요청 시 CL repo의 (각 스택 명칭)-deploy.yml이 자동으로 연계되어 배포를 진행함.
3. 빌드 시 발생하는 문제를 CI 과정에서 확인 가능함.
4. 퍼블릭 레포지토리에서 CI 진행 시 무료로 사용 가능함.
5. Discord의 Webhook URL을 이용해 알림 전송 가능함.


### 테스트 항목
- (추가 필요)




## 스크립트 (ci_test.yaml)
    on:                                                       # on: develop, main 브랜치에 push나 PR이 발생했을 때 CI 진행
      push:
        branches:
          - main
          - develop
      pull_request:
        branches:
          - main
          - develop

    jobs:                                                     # jobs: 단계별 작업들 명시
      build-and-test:                                         ## test: 테스트 환경을 위한 Github Actions Runner의 환경 구성                                                   
        name: Build + Test                                    
        runs-on: ubuntu-latest
        needs: build
        steps:
          - uses: actions/checkout@v3                         ## 코드를 Runner로 복사

          - name: Set up Python
            uses: actions/setup-python@v5
            with:
              python-version: '3.12'

          - name: Install test dependencies                   ## 및 dependencies 설치
            run: |
              python -m pip install --upgrade pip
              pip install -r requirements.txt
              pip install pytest

          - name: Run tests                                   ## 테스트 진행 후 나온 결과물을 junit xml 형태로 제공
            run: pytest --junitxml=test-results/results.xml

          - name: Upload test results                         ## 전 단계에서 제공된 junitxml 파일을 Github Actions의 Artifacts에서 확인
            uses: actions/upload-artifact@v4
            with:
              name: test-results
              path: test-results/

      coverage:                                               # coverage: 코드가 얼마만큼 실행되었나 확인하는 작업
        name: Coverage
        runs-on: ubuntu-latest
        needs: test
        steps:
          - uses: actions/checkout@v3

          - name: Set up Python
            uses: actions/setup-python@v5
            with:
              python-version: '3.12'

          - name: Install coverage tools
            run: |
              pip install coverage
              pip install -r requirements.txt

          - name: Run coverage
            run: |
              coverage run -m pytest
              coverage xml
              coverage report

          - name: Upload coverage report
            uses: actions/upload-artifact@v4
            with:
              name: coverage-report
              path: coverage.xml

      notify:                                                   
        name: Notify
        runs-on: ubuntu-latest
        needs: [lint, test, coverage]
        steps:
          - name: Notify on Success
            run: echo "All CI jobs passed"