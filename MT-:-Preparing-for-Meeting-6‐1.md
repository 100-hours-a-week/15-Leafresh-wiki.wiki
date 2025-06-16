# 📋 주간 보고 : Sprint 6

<br>

## 1. 저번 주 진행 내용 🌿

- 기간 : 2025.06.09 (월) ~ 2025.06.15 (일)

- 진행 내용 요약

    | stack | completed | not completed |
    | -- | -- | -- |
    | FE | -- | -- |  
    | BE | -- | -- |  
    | AI | - 모델 GPU 서버에 올린 후 dev에서 테스트 진행 (4개 기능) <br> - 에러 핸들링 <br> - 챗봇 SSE 적용 | - 챗봇 멀티 스레드 적용 |  
    | CL | - CI/CD 구현 완료 <br> - DEV 환경 구현 완료 <br> - 캐시문제 해결 완료 | - PROD 환경 구현 중 <br> - 모니터링 구성 중 |  

<br>

## 2. 주요 트러블슈팅 🌿

### Cloud

1. GCS와 BE(SpringBoot), FE(Nextjs) 연결 중 CORS 에러 발생
    - 문제 발생 이유: CORS Origin 헤더를 등록하지 않고 통신한 후 문제 발생
    - 해결 방식: `gsutil cors set cors.json gs://foo-bar` 명령어로 GCS에 적용 후 문제 해결
```json
// cors.json 일부 발췌
    "origin": [
      "https://local.dev-leafresh.app:3000",
      "https://dev-leafresh.app",
      "https://leafresh.app"
 ```

2. Terraform 구성 중 $ 인코딩 문제
    - 문제 발생 이유: nginx 설정 중 $ 기호만 사용할 경우, terraform이 이를 변수로 인식해 처리함 &rarr; 지정이 안된 값이므로 빈칸으로 파싱됨
    - 해결 방식: 이스케이프 문자(\$)로 변환 후 적용

3. CI/CD: action 내부 변수 공유 가능 범위
    - 문제 발생 이유: 한 job에서 발생한 값을 다른 job에서 활용하려 할 때, 각 job이 별개의 VM으로 실행됨.
    - 해결 방식: $GITHUB_OUTPUT, $GITHUB_ENV 등으로 다른 곳에서 사용하려는 변수를 별도로 저장해 사용함.

4. docker-compose로 nginx 실행 시 proxy_pass 설정 문제
    - 문제 발생 이유: docker-compose를 이용해 nginx를 실행 시, pass하려는 스택의 실행 이름을 proxy_pass로 지정하지 않아 문제 발생.
    - 하단의 코드와 같이 설정 후 해결됨.
```yml
# docker-compose.yml 일부
services:
  app:                              ## app으로 설정하면 
    image: [이미지 이름]
    container_name: [컨테이너 이름]
    restart: always
    ports:
      - [인스턴스 포트:컨테이너 포트]



# nginx 설정값 일부
    location / {
        proxy_pass http://app:3000; ## 여기도 app으로 설정해야 한다
```

5. Redis 캐시 사라짐 문제
    - 문제 발생 상황: docker-compose로 실행 중인 redis 캐시 키값이, SSH 연결이 해제된 이후 사라지는 현상 발생
    - 적용한 해결 방안 상황: daemonize yes로 설정 후 진행했지만, 계속 restart되어 해결 안됨, 로그 확인 결과 공격 아님 <br>&rarr; GCP Memorystore로 이전 확정, Cloud Monitoring 적용 확정, 내부 IP로만 접근 가능

<br>

## 3. Sprint 6 목표 🌿

- 기간 : 2025.06.16 (월) ~ 2025.06.29 (일)

- 목표
    - 

    | stack | 목표 | 예정 소요일 |
    | -- | -- | -- |
    | FE | -- | -- |
    | BE | -- | -- |
    | AI | 1. 사용자 피드백 기반 기능 추가 <br> 2. 유닛 테스트 및 코드 리팩토링 | 2-3일 <br> 7일 |
    | CL | 1. 모니터링 PROD 환경에 구축<br>2. Vault에 env 적용 후 github actions와 연동<br>3. 구축 보고서 작성 <br>4. 부하 테스트 후 로드밸런서 작동 확인 | 3일 <br>  1일 <br> 1일 <br> 1일 |

<br>

## 4. Sprint 6-1 진행 사항 🌿

- 기간 : 2025.06.16 (월) ~ 2025.06.22 (일)

- 목표


    | stack | completed | not completed |
    | -- | -- | -- |
    | FE | -- | -- |  
    | BE | -- | -- |  
    | AI | -- | -- |  
    | CL | 1. AWS EKS 환경 전환 준비: Terraform, k8s 이용 <br> 2. vault 완전 적용 <br> 3. ArgoCD, Helm 도입 | -- |  

<br>
