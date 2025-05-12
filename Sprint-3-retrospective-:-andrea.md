## 스프린트3에 대한 회고

### 1. 빅뱅배포용 인프라 배포

- @pieceofizzy(izzy.lee)와 함께 작업
- GCE, Cloud Storage 연결 작업 진행

<br>

### 2. Nginx + SSL/TLS

- 기존 http 방식 통신에서 LetsEncrypt를 이용한 https 통신으로 진화
- API 요청에 따른 프록시 설정 진행
- https 통신 작동 확인 후 Cloud DNS (leafresh.app)과 연결

<br>

### 3. GCS Signed URL 발급 작업 진행

- Signed URL 발급을 위한 계정 json key값 환경변수화 진행

<br>

---

## 스프린트4 계획

1. v1용 장애대응 문서, 구축 보고서 작성
2. v2용 환경별 (Dev, Prod) 계정 준비
3. GCP GPU 예약
4. v2용 아키텍처 마지막 비용 확인
5. 구축 시 태그 작성법 확인
6. Terraform을 이용한 마이그레이션 단순화

