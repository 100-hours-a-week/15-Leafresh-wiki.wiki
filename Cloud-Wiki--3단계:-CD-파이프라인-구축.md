## CD 파이프라인 다이어그램
![RLBDQkf05DxFKnnSwUBYukvSNBpt5jhkHBeKoXY76ffEqioCT5bHDpQ5GaChraWBjhXm4QlGBEmBPIRlqAc9Ki5T3j_vViwNAJEENIukBCHDRX4uDFcHgCDVWvisPH17eGm7yFyO4izJmJBnkp9OgI02UJFHitfOnX-H74yHmWQtNJWWBMBP3d6HetLDmtGmvP3BPAl4iNE0MMQpToUphj](https://github.com/user-attachments/assets/215da3d8-305f-45a9-b5e3-a951b50725ca)


## 설계 문서

### 사용 이유
> 현재 각 스택(FE, BE, AI, Cloud) 별로 레포지토리가 나눠져 있으며,   
> 이 상황에서 다른 서비스를 이용해 CI/CD의 복잡성을 높이는 것보다   
> Github 내부에서 작업을 진행해 효율성을 높이는 것이 좋겠다고 판단함.


### 사용 시 이점(도입 시 기대되는 이점)
1. 수작업 배포 시 소요되는 ()시간보다 ~% 낮아진 ()시간으로 해결 가능할 것으로 추정됨.   
2. 빌드 시 발생하는 문제를 CI 과정에서 확인 가능함.
3. 퍼블릭 레포지토리에서 CI 진행 시 무료로 사용 가능함.
4. Discord의 Webhook URL을 이용해 알림 전송 가능함.


### 테스트 항목
- (추가 필요)

## 스크립트 (ci_test.yaml)name: GCE Deploy via GitHub Actions

    on:
      push:
        branches:
          - main
      workflow_dispatch:     # 수동 배포도 허용

    jobs:
      deploy:
        name: Deploy to GCE (FE, BE, AI)
        runs-on: ubuntu-latest

        steps:
          - name: Checkout Cloud Repo
            uses: actions/checkout@v3

          - name: Set up Google Cloud credentials
            uses: google-github-actions/auth@v2
            with:
              credentials_json: '${{ secrets.GCP_CREDENTIALS }}'

          - name: Set up gcloud SDK
            uses: google-github-actions/setup-gcloud@v1
            with:
              project_id: your-gcp-project-id
          
          - name: Deploy FE to GCE
            run: |
              gcloud compute ssh fe-instance \
                --zone=asia-northeast3-a \
                --command="cd /home/ubuntu/fe && \
                           git pull && \
                           npm install && \
                           npm run build && \
                           sudo systemctl restart nextjs-fe"

          - name: Deploy BE to GCE
            run: |
              gcloud compute ssh be-instance \
                --zone=asia-northeast3-a \
                --command="cd /home/ubuntu/be && git pull && pip install -r requirements.txt && sudo systemctl restart be"

          - name: Deploy AI to GCE
            run: |
              gcloud compute ssh ai-instance \
                --zone=asia-northeast3-a \
                --command="cd /home/ubuntu/ai && git pull && sudo systemctl restart ai"

          - name: Notify Success
            env:
              DISCORD_WEBHOOK_URL: ${{ secrets.DISCORD_WEBHOOK_URL }}
            run: |
              curl -H "Content-Type: application/json" \
                   -X POST \
                   -d '{"content": "FE / BE / AI 배포 완료"}' \
                   "$DISCORD_WEBHOOK_URL"

      notify-failure:
        if: failure()
        runs-on: ubuntu-latest
        steps:
          - name: Notify Failure
            env:
              DISCORD_WEBHOOK_URL: ${{ secrets.DISCORD_WEBHOOK_URL }}
            run: |
              curl -H "Content-Type: application/json" \
                   -X POST \
                   -d '{"content": "배포 실패. 상태를 확인하세요."}' \
                   "$DISCORD_WEBHOOK_URL"

