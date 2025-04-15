## CI 파이프라인 다이어그램
![RLBDQkf05DxFKnnSwUBYukvSNBpt5jhkHBeKoXY76ffEqioCT5bHDpQ5GaChraWBjhXm4QlGBEmBPIRlqAc9Ki5T3j_vViwNAJEENIukBCHDRX4uDFcHgCDVWvisPH17eGm7yFyO4izJmJBnkp9OgI02UJFHitfOnX-H74yHmWQtNJWWBMBP3d6HetLDmtGmvP3BPAl4iNE0MMQpToUphj](https://github.com/user-attachments/assets/215da3d8-305f-45a9-b5e3-a951b50725ca)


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
    on:                                                       # 트리거 조건: main 브랜치에 push하거나, PR이 발생할 때 작동한다.
      push:
        branches:
          - main
      pull_request:

    jobs:                                                     # Job 설정:  build-test 명칭의 작업을 ubuntu-latest 환경에서 실행한다.
      build-test:
        runs-on: ubuntu-latest

        steps:                                                # 단계별 작업 진행 순서:
          - name: Checkout to Github Action runner            ## Github Action runner 실행환경으로 repo의 코드를 복사한다.
            uses: actions/checkout@v3

          - name: Set up Java                                 ## oracle JDK 21을 runner에 설치한다.
            uses: actions/setup-java@v3
            with:
              distribution: 'oracle'
              java-version: '21'

          - name: Grant execute permission for Gradle         ## Gradle 설치
            run: chmod +x ./gradlew

          - name: Build with Gradle                           ## Gradle을 이용해 빌드 진행
            run: ./gradlew build

          - name: Run tests                                   ## CD 단계로 넘어가기 전 테스트 진행
            run: ./gradlew test


