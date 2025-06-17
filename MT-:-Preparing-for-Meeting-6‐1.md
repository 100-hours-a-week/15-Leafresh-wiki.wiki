# 📋 주간 보고 : Sprint 5 -> Sprint 6

<br>

## 1. 저번 주 진행 내용 🌿

- 기간 : 2025.06.09 (월) ~ 2025.06.15 (일)
- 주요 내용 : 모든 파트 API 연동 및 테스트 
- 진행 내용 요약

    | stack | completed | not completed |
    | -- | -- | -- |
    | **FE** | - V2 페이지 개발 <br> - dev 통신 연결  | - 챗봇 SSE 기능 연동 및 개발 <br> - UCT 기반 시간 핸들링 |  
    | **BE** | - Redis 기반 인증 피드 구현 및 TTL + DB fallback 구조 적용 <br> - 나뭇잎 상점 재고 캐시 및 Lua Script 기반 원자적 처리 로직 구현 <br> - 챗봇 SSE 전송 구조 개선 및 Virtual Thread 도입 및 연동 테스트 완료 <br> - Memory Store, Cloud SQL 전환 및 환경변수 적용 완료 | - 챗봇 SSE 종료 시 연결 안정성 점검 및 예외 케이스 정리 필요<br> - 캐시 TTL 정책 미세 튜닝 필요 <br> - 인증 피드 fallback 시점의 TTL 재적용 로직 추가 예정 |  
    | **AI** | - (4개 기능) 자체 모델 GPU 서버에 올린 후 dev에서 테스트 진행  <br> - 에러 핸들링 <br> - 챗봇 SSE 적용 | - 챗봇 멀티 스레드 적용 |  
    | **CL** | - CI/CD 구현 <br> - DEV 환경 구축 <br> - 서버 캐시 문제 해결 | - PROD 환경 구축 <br> - 모니터링 구성 |  

<br>

## 2. 주요 트러블슈팅 🌿

## FE

### 1. 롱폴링

- 대상: (개인, 단체) 챌린지 인증 결과, 피드백, 단체 챌린지 생성 검열 (중복 시간의 챌린지 방지 등)
- 증상:
    - 컴포넌트가 언마운트되면, 롱폴링 요청이 중단됨
    - 롱폴링 fetch가 컴포넌트에 종속되어 버리기 때문
- 해결책:
    - 롱폴링 요청이 필요한 `id` 값을 localStorage에 저장 후, 전역 상태로 저장하여 백그라운드에서 실행 <br>
       → 페이지 어디에 위치해있든, 롱폴링 결과를 정상적으로 받으면 알림 (토스트) 가 띄워진다.
    
    ```tsx
    
    const PollingWatcher = () => {
      const openToast = useToast()
      const { personalChallengeIds, removeChallengeId } = usePollingStore()
    
      /** 이벤트 핸들러 */
      const handleOnCompleteChallenge = (type: PollingTarget, challengeId: number) => {
        // #1. 챌린지 제거
        removeChallengeId(challengeId)
    
        // #2.토스트 띄우기
        openToast(ToastType.Success, `인증 결과 도착!\n알림창을 확인해주세요`)
      }
      return (
        <>
          {personalChallengeIds.map(id => (
            <PollingChallengeResult
              key={id}
              type={PollingTarget.PERSONAL_CHALLENGE_VERIFICATION_RESULT}
              challengeId={id}
              onComplete={handleOnCompleteChallenge}
            />
          ))}
        </>
      )
    }
    ```
    
    ```tsx
    const RootLayout = ({children}: Readonly<{children: React.ReactNode}>) => {
      return (
        <>
          <PollingWatcher /> {/* 롱폴링 상태 조회  */}
          {children}
        </>
      )
    }
    ```

### 2. 프론트엔드 프록시 API Route 추가

- 증상 : dev, prod 배포 환경에서 통신 API 경로를 사설 IP 주소(`10.x.x.x`)로 설정해두면, CSR을 수행하는 코드에서 dev 서버에 요청이 아닌 클라이언트의 내부망으로 요청이 보내지는 문제 발생
    
<img width="615" alt="image" src="https://github.com/user-attachments/assets/ab7064ff-9625-4fb2-9f09-1498e24ff744" />

    
- 해결책:
    - 프론트의 모든 요청을 `nextjs` 서버로 보낸 후, `Spring-Boot`로 보내는 프록시 기능을 구현
        
        ```tsx
        // app/api/proxy/[...path]
        /**
         * 로컬 : https://springboot.dev-leafresh.app
         * 배포 : http://10.x.x.x:8080 // 실제 배포 경로
         */
        const BACKEND_ORIGIN = process.env.NEXT_PUBLIC_API_URL!
        
        const proxyToBackend = async (method: string, req: NextRequest) => {
          const backendPath = req.nextUrl.pathname.replace(/^\/api\/proxy\//, '')
          const search = req.nextUrl.search
          const url = `${BACKEND_ORIGIN}/${backendPath}${search}`
        
          // 🟢 요청 헤더 복사
          const headers = new Headers()
          req.headers.forEach((value, key) => {
            headers.set(key, value)
          })
        
          // 🟢 바디 처리 (GET 외)
          let body: BodyInit | undefined = undefined
          if (method !== 'GET' && method !== 'HEAD') {
            body = await req.text()
          }
        
          const response = await fetch(url, {
            method,
            headers,
            body,
            credentials: 'include', // 중요: 쿠키 전달
          })
        
          // ✅ 응답 헤더 복사
          const responseHeaders = new Headers()
        
          // 1. 일반 헤더 복사 (Set-Cookie 제외)
          response.headers.forEach((value, key) => {
            if (key.toLowerCase() !== 'set-cookie') {
              responseHeaders.set(key, value)
            }
          })
        
          // 2. Set-Cookie 복사 (중복 허용)
          const rawSetCookie = response.headers.get('set-cookie')
          const allSetCookies = rawSetCookie ? rawSetCookie.split(',').filter(v => v.toLowerCase().includes('expires=')) : []
        
          for (const cookie of allSetCookies) {
            responseHeaders.append('Set-Cookie', cookie)
          }
        
          // 🟢 응답 바디 복사
          let responseBody: BodyInit | null = null
          if (response.status !== 204) {
            responseBody = await response.arrayBuffer()
          }
        
          return new Response(responseBody, {
            status: response.status,
            headers: responseHeaders,
          })
        }
        
        // ✅ 모든 메서드 라우팅
        export async function GET(req: NextRequest) {
          return proxyToBackend('GET', req)
        }
        export async function POST(req: NextRequest) {
          return proxyToBackend('POST', req)
        }
        export async function PUT(req: NextRequest) {
          return proxyToBackend('PUT', req)
        }
        export async function DELETE(req: NextRequest) {
          return proxyToBackend('DELETE', req)
        }
        export async function PATCH(req: NextRequest) {
          return proxyToBackend('PATCH', req)
        }
        ```
        
- 단점
    - Next.js에 불필요하게 모든 요청에 부하가 가해진다.
    - 확장성 ❌ : 사설 IP 주소로 통신하다 보니, 서버의 IP가 바뀐다거나 (내부 DNS로 해결가능 - 비용) /  MSA 환경에서 다른 VPC에 서버가 위치하는 경우 또 다른 프록시 구현 필요 (협업)

## AI

## ChatBot
### 1. 양자화 설정 변경 (8비트 → 4비트)
- 증상: 8비트 양자화 시 메모리 부족 및 OOM(Out of Memory) 발생
- 원인: 
  - 8비트 양자화가 float16보다 메모리를 더 많이 사용하는 경우 발생
  - 임시 버퍼와 추가 메모리 오버헤드로 인한 문제
- 해결책: 4비트 양자화로 변경
 ```py
  # 현재 코드
  device = "cuda" if torch.cuda.is_available() else "cpu"
  quantization_config = BitsAndBytesConfig(
      load_in_4bit=True,  # 4비트 양자화 활성화
      bnb_4bit_compute_dtype=torch.float16,  # 계산은 16비트로 수행
      bnb_4bit_use_double_quant=True,  # 이중 양자화로 메모리 추가 절약
      bnb_4bit_quant_type="nf4" # Normalized Float 4‑bit
  )
  ```
- 양자화 타입 문제:
  - `fp4`는 CPU에서 지원되지 않음
  - GPU에서는 `fp4`가 정상 동작

### 2. 빈 이벤트 전송 방지(SSE)

- 증상:
  - `event:null` 이벤트가 프론트엔드로 전송되는 문제 발생
  - 유효하지 않은 이벤트로 인한 프론트엔드 처리 오류

- 원인:
  - LLM 모델에서 반환되는 이벤트 중 예외처리에 해당 되지 않는 경우가 발생
  - 이러한 빈 이벤트가 그대로 프론트엔드로 전송되어 문제 발생

- 해결책:
  - `chatbot_router.py`의 이벤트 처리 로직 수정:
  ```python
   if not event_type or not data_from_llm_model:
      continue  # 유효하지 않은 이벤트는 건너뛰기
  ```

## Cloud

### 1. GCS와 BE(SpringBoot), FE(Nextjs) 연결 중 CORS 에러 발생
    - 문제 발생 이유: CORS Origin 헤더를 등록하지 않고 통신한 후 문제 발생
    - 해결 방식: `gsutil cors set cors.json gs://foo-bar` 명령어로 GCS에 적용 후 문제 해결
```json
// cors.json 일부 발췌
    "origin": [
      "https://local.dev-leafresh.app:3000",
      "https://dev-leafresh.app",
      "https://leafresh.app"
 ```

### 2. Terraform 구성 중 $ 인코딩 문제
    - 문제 발생 이유: nginx 설정 중 $ 기호만 사용할 경우, terraform이 이를 변수로 인식해 처리함 &rarr; 지정이 안된 값이므로 빈칸으로 파싱됨
    - 해결 방식: 이스케이프 문자(\$)로 변환 후 적용

### 3. CI/CD: action 내부 변수 공유 가능 범위
    - 문제 발생 이유: 한 job에서 발생한 값을 다른 job에서 활용하려 할 때, 각 job이 별개의 VM으로 실행됨.
    - 해결 방식: $GITHUB_OUTPUT, $GITHUB_ENV 등으로 다른 곳에서 사용하려는 변수를 별도로 저장해 사용함.

### 4. docker-compose로 nginx 실행 시 proxy_pass 설정 문제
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

### 5. Redis 캐시 사라짐 문제
    - 문제 발생 상황: docker-compose로 실행 중인 redis 캐시 키값이, SSH 연결이 해제된 이후 사라지는 현상 발생
    - 적용한 해결 방안 상황: daemonize yes로 설정 후 진행했지만, 계속 restart되어 해결 안됨, 로그 확인 결과 공격 아님 <br>&rarr; GCP Memorystore로 이전 확정, Cloud Monitoring 적용 확정, 내부 IP로만 접근 가능

<br>

## 3. Sprint 6 목표 🌿

- 기간 : 2025.06.16 (월) ~ 2025.06.29 (일)
- 내용 : 프로젝트 고도화 및 유저 피드백 반영
- 목표

    | stack | 목표 | 예정 소요일 |
    | -- | -- | -- |
    | FE | 1. 사용자 피드백 받기 링크 추가 <br> 2. 코드 리펙토링 (FSD 구조) <br> 3. 공통 기능 유닛 테스트 작성 <br> 4. 최적화 (코드) - 메모이제이션 등 <br> 5. 정적 요소 최적화 | 1. 1일 <br> 2. 1일 <br> 3. 3일 <br> 4. 4일 <br> 5. 4일   |
    | BE | 1. 캐시 TTL 전략 고도화 및 DB fallback 로직 정비 <br> 2. 챗봇 SSE 종료 처리 안정성 보완 및 예외 핸들링 재정비 <br> 3. 테스트 커버리지 확대 (캐시 fallback 및 예외 경로 포함) | 병렬 진행 |
    | AI | 1. 사용자 피드백 기반 기능 추가 <br> 2. 유닛 테스트 및 코드 리팩토링 | 2-3일 <br> 7일 |
    | CL | 1. 모니터링 PROD 환경에 구축<br>2. Vault에 env 적용 후 github actions와 연동<br>3. 구축 보고서 작성 <br>4. 부하 테스트 후 로드밸런서 작동 확인 | 3일 <br>  1일 <br> 1일 <br> 1일 |

<br>


## (번외 고민) UTC / KST 시간 
인스턴스, 데이터베이스 등은 UTC 기준 / 클라이언트 시간은 KST 기준

### 고민1. 국제화를 해야할까?
- 클라이언트를 KST로 고정해야 할지, 다양한 환경에서 접속을 함을 가정해야 할지

<img width="478" alt="image" src="https://github.com/user-attachments/assets/cc898d83-066d-4457-8adf-50fb7fa14e21" />


### 고민2. 시간 적용 방법
- KST와 UTC는 9시간 차이가 존재하는데, 이에 대한 보정을 어디서 해주는지.  <br>
  -> 인증 피드 생성 시간 : DB에서의 생성 시간 = UTC <br>
  -> 클라이언트에게 보여주는 시간 : 클라이언트에서 생성 시간 = KST

방법1. 인스턴스와 데이터베이스 등 모든 클라우드 환경을 KST로 통일
방법2. 프론트엔드에서 사용자 위치에 따라 시간 정적 표시


