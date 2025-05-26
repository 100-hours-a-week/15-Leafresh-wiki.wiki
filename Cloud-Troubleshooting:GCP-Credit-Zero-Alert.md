# GCP 비용 알림이 무료 크레딧 사용 중 ₩0.00으로 표시되는 문제

## 문제 요약
GCP Cloud Monitoring 기반 비용 알림이, 무료 크레딧 사용중에는 항상 0원으로 표시되어 실사용량을 파악할 수 없는 문제 발생

## 문제 상황
서비스 운영 중 비용 알림 메시지가 항상 0원으로 표시됨:
```
💸 [GCP VM 비용 알림]
🗓️ 어제 날짜: 2025-05-21
📈 사용 요금: ₩0.00
```
하지만 실제 BigQuery Billing Export를 확인해보니 전일 사용 금액은 4,781.61원에 해당했음.
→ 비용 알림 시스템이 실제 사용량을 반영하지 못함

## 원인 분석
- GCP에서 제공하는 기본 Billing Alert 및 Monitoring 기반 비용 추적은 청구 금액(billingAmount) 기준임
- 하지만 **무료 크레딧 사용분은 청구되지 않으므로 billingAmount = 0**으로 기록됨
- 따라서 무료 크레딧 소진을 추적하거나 실 사용량을 파악하기에는 부적절함

## 해결 방법

### STEP 1: BigQuery Billing Export 설정

- 콘솔에서 `Billing > Settings > Export billing data to BigQuery` 진입
- Export 유형: `Detailed usage cost data with resource-level information` 선택
- Export 대상: 예) `leafresh.billing_dataset.[TABLE_NAME]`

### STEP 2: 사용량 계산 쿼리 작성

BigQuery에 아래 쿼리를 작성하여 전일 사용 금액과 누적 금액, 남은 크레딧 계산:

```sql
SELECT
  ROUND(SUM(IF(usage_start_time >= TIMESTAMP_SUB(TIMESTAMP(CURRENT_DATE()), INTERVAL 1 DAY)
               AND usage_start_time < TIMESTAMP(CURRENT_DATE()), cost, 0)), 2) AS yesterday_cost,
  ROUND(SUM(cost), 2) AS total_cost
FROM
  `leafresh.billing_dataset.<테이블>`
```

### STEP 3: Cloud Function 구성 수정 

Python 기반 GCP Cloud Function을 수정하여 위 쿼리를 실행하고, Discord로 알림 전송:

```python
import functions_framework
from google.cloud import bigquery
import requests
import os

DISCORD_WEBHOOK_URL = os.environ.get("DISCORD_WEBHOOK_URL")
PROJECT_ID = "leafresh"
INITIAL_CREDIT = 417921.28  # 총 무료 크레딧 (₩)

QUERY = """
SELECT
  ROUND(SUM(IF(usage_start_time >= TIMESTAMP_SUB(TIMESTAMP(CURRENT_DATE()), INTERVAL 1 DAY)
               AND usage_start_time < TIMESTAMP(CURRENT_DATE()), cost, 0)), 2) AS yesterday_cost,
  ROUND(SUM(cost), 2) AS total_cost
FROM
  `leafresh.billing_dataset.[TABLE_NAME]`
"""

@functions_framework.http
def daily_credit_report(request):
    try:
        client = bigquery.Client(project=PROJECT_ID)
        query_job = client.query(QUERY)
        row = list(query_job.result())[0]

        yesterday_cost = row.yesterday_cost or 0
        total_cost = row.total_cost or 0
        remaining_credit = max(0, INITIAL_CREDIT - total_cost)

        message = (
            f"💰 **GCP 전일 비용 보고서**\n"
            f"• 어제 사용 금액: ₩{yesterday_cost:,.2f}\n"
            f"• 누적 사용 금액: ₩{total_cost:,.2f}\n"
            f"• 남은 무료 크레딧: ₩{remaining_credit:,.2f}"
        )
        requests.post(DISCORD_WEBHOOK_URL, json={"content": message})
        return "알림 전송 완료", 200

    except Exception as e:
        return f"[에러] 비용 처리 중 오류: {e}", 500
```

### STEP 4: 수정된 Cloud Function 배포 

```bash
gcloud functions deploy daily_credit_report \
  --runtime python310 \
  --trigger-http \
  --entry-point daily_credit_report \
  --region asia-northeast3 \
  --set-env-vars DISCORD_WEBHOOK_URL=https://discord.com/api/webhooks/[비용알람용 WebookURL] \
  --allow-unauthenticated
```

### STEP 5: Cloud Scheduler로 자동 실행 재등록

```bash
gcloud scheduler jobs create http daily-gcp-credit-report \
  --schedule "0 8 * * *" \
  --uri "https://asia-northeast3-leafresh.cloudfunctions.net/daily_credit_report" \
  --http-method GET \
  --time-zone "Asia/Seoul"
```

## 최종 결과 (Discord 알림)
```
💰 GCP 전일 비용 보고서
• 어제 사용 금액: 4,781.61원
• 누적 사용 금액: 178,982.92원
• 남은 무료 크레딧: 238,938.36원
```