
## 1. 수행한 일

- CI/CD 파이프라인 구축

- Docker 기반 Dev 환경 구성 완료
    - Terraform 활용

- HashiCorp Vault, Grafana (Loki, Public DashBoard), Prometheus(AlertManager), Jaeger) 자료조사

<br>

## 2. 트러블슈팅 및 개선 사항
- GCS: CORS
- Vault: 자체 docker-compose.yml로 실행 중 nginx 연결 오류
- Terraform: tpl 작성 중 인코딩 오류 (\$로 해결)
- Github Action: json 파일 BASE64로 인코딩 후 작업
- Github Action: if, needs 연관성
- Github Action: job, name 간 변수 공유
- docker: exec, attach 차이점
- docker: docker-compose.yml의 실행명 + nginx의 proxy_pass 이름 설정 (app:8000)

<br>

## 3. 느낀점

- 빅뱅배포가 참 쉬운 거라는 걸 느꼈다.

<br>

## 4. 다음 스프린트 개선 사항

- Vault, 모니터링 시스템 도입
- 문서화
- k8s + EKS 도입

<br>


