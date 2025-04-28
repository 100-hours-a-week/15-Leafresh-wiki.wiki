# **배경 (Background)**

- **프로젝트 목표 (Objective):** 사용자 및 AI가 사용하는 이미지 업로드 흐름을 효율적이고 보안적으로 안정된 방식으로 구성하여 서버 트래픽을 줄이고, 이미지 관련 기능의 확장성과 유지보수성을 확보함.
    - **Key Result 1:** 게시글, 인증 등에서 이미지 업로드 지연 없이 평균 응답 시간 300ms 이내 유지
    - **Key Result 2:** 백엔드 서버 저장 부담 0%, 오직 presigned URL 기반 처리 유지
    - **Key Result 3:** 고아 이미지 정리 자동화율 100% (일 단위 스케줄러로 S3에서 이동 및 삭제)
- **문제 정의 (Problem):**
    - 게시글, 인증 등에서 이미지가 빈번하게 업로드되며, 백엔드를 거쳐 처리하면 서버 부하가 증가하고 업로드 실패율도 높아짐
    - 이미지 업로드 이후 즉시 활용되지 않거나 삭제되지 않은 "고아 이미지"가 누적될 수 있음
    - presigned URL을 통한 직접 업로드 구조에서는 보안 및 삭제 정책이 명확해야 함
- **가설 (Hypothesis):** presigned URL을 통해 클라이언트가 직접 업로드하고, 필요한 URL만 DB에 저장하며, 주기적으로 고아 이미지를 자동 정리하면 시스템 부하를 줄이면서도 보안성과 기능성을 모두 확보할 수 있다.

# **목표가 아닌 것 (Non-goals) (Optional)**

- 이미지 리사이징, 썸네일 자동 생성 등의 이미지 가공 기능은 이 도메인 범위에 포함되지 않음
- AI 판별을 위한 이미지 분석 및 활용은 별도 도메인(AI 또는 인증 도메인)에서 처리하며, 이 도메인에서는 이미지 전송 준비까지만 책임짐
- 게시글/인증 등에서 실제 어떤 목적으로 이미지를 활용하는지는 이미지 도메인의 관점에서는 비관여

# **설계 및 기술 자료 (Architecture and Technical Documentation)**

### 시스템 구성 요약

```
[Client] 
   └──(1) POST /s3/images/presigned-url  → 백엔드 presigned URL 발급
       ← (2) UploadUrl + FileUrl 반환
   └──(3) PUT 이미지 to S3 directly
   └──(4) 최종 메타데이터 포함 API 요청 (post, verification 등에서 fileUrl 포함)
[Backend]
   └──(5) S3 presigned URL 생성 및 전달
   └──(6) fileUrl을 DB에 저장
   └──(7) 삭제 요청 수신 시 soft delete 기록 후 고아 이미지 정리 대기
[S3]
   └──(8) 매일 새벽 3시: soft deleted 이미지 → delete/로 이동 후 실제 삭제
```

### 설계 흐름

```
1. presigned URL을 발급 → 프론트에서 S3에 이미지 업로드
2. 업로드된 이미지의 URL을 관련 테이블 (게시글, 인증, 예시 이미지 등)에 저장
3. 삭제 요청 → 해당 테이블의 `deleted_at` 컬럼에 timestamp 저장
4. 매일 새벽 3시 → 백엔드 스케줄러가 deleted_at IS NOT NULL 조건을 통해 삭제 예약된 이미지 URL만 필터링
5. 필터링된 이미지 URL들을 기준으로 S3의 delete/ 폴더로 먼저 이동시키고,
이동된 이후 1일 이상 경과한 이미지부터 실제로 S3 Object API를 호출하여 삭제 수행
6. 이 구조를 통해 사용자 실수에 대비한 삭제 유예 기간을 제공하고, 동시에 이미지 저장 비용 및 정합성 관리를 자동화함
7. S3 delete API 호출 실패 시에는 최대 3회까지 재시도(Exponential Backoff)를 수행하며,
연속 실패 시에는 별도 테이블에 로그를 기록하고, 향후 스케줄러를 통해 재시도함으로써 운영 안정성을 확보함
```

## API 명세

### **presigned URL 발급 API**

- **Method:** `POST /s3/images/presigned-url`
- **Request Body:**
    
    ```json
    {
      "fileName": "post-image-123.png",
      "contentType": "image/png"
    }
    ```
    
- **Response:**
    
    ```json
    {
      "status": 200,
      "message": "presigned url을 발급받았습니다.",
      "data": {
        "uploadUrl": "https://s3.amazonaws.com/bucket/.../upload",
        "fileUrl": "https://cdn.leafresh.com/.../post-image-123.png"
      }
    }
    ```
    
- **구현 상세:**
    1. 클라이언트로부터 `fileName`, `contentType`을 입력받아 검증한다.
    2. AWS SDK (예: `AmazonS3.generatePresignedUrl`)를 사용해 `putObject`용 presigned URL을 생성한다.
    3. 클라이언트가 업로드 후 참조할 수 있도록 fileUrl도 함께 응답에 포함한다.
    4. 발급 시점에는 DB 저장을 하지 않으며, 이후 실제 사용 도메인(post, verification 등)에 fileUrl이 DB에 저장됨
    5. Content-Type은 image/png, image/jpeg 등 화이트리스트 기반으로 허용한다.
- **검증/에러:**
    - 400: 잘못된 형식
    - 400: 지원하지 않는 Content-Type
    - 500: 서버 내부 오류

### **이미지 업로드 API**

- **Method:** `PUT /s3/images`
- **Request Body:**
    
    ```json
    {
      "imageUrl": "https://cdn.leafresh.com/.../post-image-123.png"
    }
    ```
    
- **Response:**
    
    ```json
    {
      "status": 201,
      "message": "S3에 이미지를 등록하였습니다.",
      "data": null
    }
    ```
    
- **구현 상세**
    1. 프론트에서 업로드 완료된 fileUrl을 백엔드에 전달
    2. 해당 fileUrl은 게시글, 인증, 예시 이미지 등과 연계되는 도메인에 DB 컬럼으로 저장됨
        - 예시: `post_images.image_url`, `group_challenge_verifications.image_url`, `personal_challenge_example_images.image_url`
    3. 해당 테이블에서 soft delete 처리 시 함께 제거될 수 있도록 관리됨 (`deleted_at`)
- **예외 처리**
    - URL 형식 오류 또는 경로 위변조 → 400
- **비고:**
    - 등록은 실제 업로드 후 URL을 저장하고, 해당 URL이 추후 어떤 리소스(post, 인증 등)에 연결될 수 있도록 연결만 설정
    - 다중 이미지 등록은 개별 호출로 처리

### **구현 상세**

- **presigned URL 발급 로직**
    1. 클라이언트에서 업로드할 이미지의 파일명, Content-Type을 백엔드로 요청
    2. 백엔드는 AWS SDK를 사용하여 `putObject`용 presigned URL 생성
    3. 해당 URL과 파일 접근용 CDN 기반 fileUrl을 클라이언트에 응답
- **업로드 등록 로직**
    1. 프론트는 presigned URL을 통해 S3에 직접 업로드 수행 (`PUT`)
    2. 업로드가 완료되면 fileUrl을 백엔드에 전달하여 `uploaded` 상태로 등록
    3. 이 fileUrl은 실제로는 게시글 이미지, 인증 이미지 등에서 참조됨
- **삭제 요청 및 유예 처리**
    1. 삭제 요청은 해당 리소스(게시글, 인증 등)의 `deleted_at` 값을 갱신
    2. 매일 03시에 실행되는 백엔드 스케줄러는 `deleted_at IS NOT NULL` 조건을 만족하는 URL을 필터링
    3. 해당 이미지를 `/delete/` 디렉토리로 이동시키고, 이후 1일이 지나면 S3에서 영구 삭제
- **삭제 실패 대응 및 재시도 로직**
    1. AWS S3 삭제 API 요청이 실패할 경우, `s3_delete_failures` 테이블에 실패 정보를 저장
    2. 최대 5회까지 Exponential Backoff 방식으로 재시도
    3. 재시도에도 실패하면 `scheduled_retry_at` 값을 통해 추후 스케줄러 재시도 대상에 포함
    4. 관리자 대시보드 또는 로그 시스템에서 모니터링 가능하도록 연계

### 데이터베이스 스키마 (ERD)

- S3 이미지 URL은 각 도메인의 테이블에 직접 저장되며, 이미지 삭제 시 해당 URL 컬럼이 속한 테이블의 deleted_at 필드를 갱신함
- 이후 백그라운드 작업은 `deleted_at IS NOT NULL` 조건을 통해 고아 이미지를 S3에서 삭제함
- 이때 S3 삭제 요청(API 호출)이 실패하는 경우를 기록하기 위해 `s3_delete_failures` 테이블을 별도로 운영함
- 실패한 이미지 URL, 실패 사유, 재시도 횟수, 다음 재시도 예정 시각 등의 정보를 저장하고, 이후 스케줄러 또는 백그라운드 워커가 주기적으로 재시도 수행
- 일정 횟수 이상 실패 시 관리자 알림 혹은 대시보드에서 확인할 수 있도록 연계 가능함
- 이 구조를 통해 이미지 정리 로직의 신뢰성을 높이고, S3와의 통신 장애 시에도 운영 중단 없이 안정적으로 재처리 가능함

### 재시도 기준 (Retry Policy)

- **기본 정책:** S3 삭제 요청이 실패할 경우, 실패 내역을 `s3_delete_failures` 테이블에 기록하고 일정 시간 이후 재시도하도록 예약함
- **재시도 간격:** 최초 실패 시 10분 후 재시도하며, 이후 실패할 때마다 지수 백오프(Exponential Backoff) 방식으로 간격을 늘림
    - 예: 1회차 → 10분 후, 2회차 → 30분 후, 3회차 → 1시간 후, 4회차 → 3시간 후 …
- **최대 재시도 횟수:** 기본값은 5회로 설정하며, 5회 이상 실패할 경우 추가 재시도는 중단하고 관리자 알림 또는 대시보드에서 수동 조치 대상에 포함됨
- **재시도 조건:** 다음 중 하나에 해당하는 경우만 재시도 수행
    - `scheduled_retry_at` ≤ 현재 시각
    - `retry_count` < `max_retry_threshold`
- **에러 유형 분류 및 처리 방향:**
    - **네트워크 타임아웃 / 일시적 오류 (5xx):** 재시도 대상
    - **존재하지 않는 객체 / 접근 권한 오류 (4xx):** 비재시도 대상으로 분류하고 종료 처리 (예: `AccessDenied`, `NoSuchKey`)

### 삭제 성공 시 후처리 로직 (Post-Delete Handling)

- 삭제가 성공하면 다음 로직을 수행하여 정합성을 유지함:
    1. `s3_delete_failures` 테이블에서 해당 `image_url`의 레코드를 **즉시 삭제** 또는 `deleted_at`을 갱신하여 soft delete 처리
    2. 로그 기록: 삭제 성공 로그를 운영 로그 시스템 또는 모니터링 시스템에 전송
    3. 선택적으로 이미지 연관 테이블(예: 게시글 이미지, 인증 이미지)의 soft delete (예: `deleted_at = TIMESTAMP`)
- 삭제 성공 후 기록은 데이터 정합성 점검 및 운영 트래킹을 위한 로그 또는 모니터링 지표로 활용될 수 있음

## **사용 기술 (Optional)**

- AWS S3 + CloudFront (정적 이미지 호스팅 및 CDN)
- Spring Cloud AWS S3 SDK (`generatePresignedUrl`)
- 스케줄러: Spring `@Scheduled(cron = "0 3 * * *")`
- 삭제용 API: AWS SDK `deleteObject`
- 로그 및 모니터링: CloudWatch + Discord 알림 연동 (선택)

# **이외 고려사항들 (Other Considerations) (Optional)**

- **보안:** presigned URL은 유효 시간 짧게 설정 (5분 내외), 외부 노출 제한
- **동시성:** 이미지 업로드 후 등록 요청 누락 방지 위해 uploadUrl, fileUrl 페어로 추적 가능하게 설계
- **오남용 방지:** MIME 타입 화이트리스트 적용 (`image/jpeg`, `image/png`, `image/webp` 등)
- **삭제 누락 방지:** delete 폴더 이동 → 이후 실제 삭제까지 1일 딜레이로 삭제 복구 대응 가능

# **함께 논의하고 싶은 내용 (Open Questions) (Optional)**

- 삭제 대기 시간: soft delete → 실제 삭제까지 24시간 유예 or 즉시 삭제 여부?
- 다중 이미지 업로드 시 batch 등록 허용 여부

# **용어 정의 (Glossary) (Optional)**

| 용어 | 설명 |
| --- | --- |
| uploadUrl | 프론트가 직접 PUT 요청하여 S3에 이미지 업로드하는 주소 |
| fileUrl | 업로드 완료된 이미지에 접근 가능한 CDN 주소. 백엔드 DB에는 이 URL만 저장 |
| presigned URL | 인증 정보 없이 S3에 직접 접근 가능한 임시 URL |
| orphaned image | 사용자가 업로드했으나 DB에 등록되지 않거나 삭제된 이미지. 주기적으로 삭제 대상이 됨 |
| deleted_at | 이미지가 삭제 요청된 시간을 의미하며, 실제 삭제 여부는 이후 스케줄러에 의해 결정됨 |