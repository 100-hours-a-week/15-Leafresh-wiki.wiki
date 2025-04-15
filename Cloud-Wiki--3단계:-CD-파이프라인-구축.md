## CD 파이프라인 다이어그램



## 설계 문서

### 사용 이유
> 현재 각 스택(FE, BE, AI, Cloud) 별로 레포지토리가 나눠져 있으며,   
> 이 상황에서 다른 서비스를 이용해 CI/CD의 복잡성을 높이는 것보다   
> Github 내부에서 작업을 진행해 효율성을 높이는 것이 좋겠다고 판단함.


### 사용 시 이점(도입 시 기대되는 이점)
1. 수동으로 서버에 접속해 빌드하는 방식보다 시간이 절약됨.   
2. 수동 배포 시 발생할 수 있는 인재를 예방함.
3. 빠른 피드백과 개선 사이클이 단축되어 빠른 개발 및 업데이트가 가능함.
4. 여러 개발자가 개발한 레포지토리 내용을 동시에 CD 할 수 있음.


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

