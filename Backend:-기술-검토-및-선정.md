기술 검토 및 선정
=
**Leafresh** 프로젝트는 환경 기반 챌린지를 운영하는 플랫폼으로, **인증 제출, AI 피드백, 커뮤니티 활동, 나뭇잎 상점의 실시간 구매 처리** 등 다양한 기능을 제공합니다.

본 문서는 프로젝트 전반의 아키텍처와 서비스 흐름에 적합한 **언어, 프레임워크, 빌드 도구, 테스트 전략, 인프라, 인증 방식, 메시징 시스템 등**에 대해 기술적 기준에 따라 **비교 검토하고 최종적으로 선정한 이유**를 기록한 문서입니다.

선정 과정에서는 다음과 같은 항목을 고려했습니다:

- 실무 기준의 성능, 확장성, 유지보수 편의성
- 팀의 경험과 숙련도
- CI/CD 및 협업 흐름과의 통합성
- 실시간성/정확성/트랜잭션 요구사항 등 **도메인 특화 조건**

이 문서는 향후 유지보수와 팀 내 아키텍처 공유에도 참고 기준이 될 수 있도록 구성하였습니다.


---


## Java 버전 기술 검토 및 선정 - JDK 21

### 1. Java LTS 버전 비교

| 버전 | 릴리스 | 지원 종료 | 주요 기능 | Spring Boot 3.x 호환 |
| --- | --- | --- | --- | --- |
| Java 8 | 2014 | 2030 (Oracle) | Lambda, Stream API, Optional, LocalDateTime 등 | X (3.x 미지원) |
| Java 11 | 2018 | 2026 | var, Files API 개선, 모듈 시스템 | O |
| Java 17 | 2021 | 2029 | Pattern Matching (switch), Sealed Class, Foreign API | O |
| Java 21 | 2023 | 2030 | Virtual Threads, String Templates, Record Pattern, ZGC 지원 | O (공식 권장) |

> **Spring Boot 3.4.5**에서는 Java 17 이상이 필수이며, Java 21은 **Spring 공식 권장 JDK이자 가장 최신의 LTS**입니다. ([공식 문서 참고](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-3.2-Release-Notes))
> 

### 2. 동시성 및 서버 메모리 구조 비교

#### Java 8 - 17: 플랫폼 스레드 기반

- `Thread per Request`: 요청당 하나의 OS 스레드 할당 → 수천 개 스레드가 한계
- 커널 스레드 사용으로 메모리 비용 증가, 컨텍스트 스위칭 비용 발생
- 일반적으로 2,000~4,000개 수준에서 병목 발생 (메모리, GC, OS 한계)

#### Java 21: Virtual Thread (Project Loom)

- **수십만 개의 경량 스레드 생성 가능**
- 실제 OS 스레드에 종속되지 않고, JVM 내부에서 **경량 스케줄링 처리** → 메모리 사용량 획기적 절감
- 블로킹 I/O (JDBC, Socket, File I/O 등)에도  **병렬 처리 가능**, 코드 비동기화 필요 없음
- `Executors.newVirtualThreadPerTaskExecutor()`로 블로킹 작업 효율 처리

> Leafresh는 인증 제출, 챗봇 응답, 알림 전송 등 **블로킹 I/O와 높은 동시성**이 필요한 구조이므로, Virtual Thread가 적합합니다.
> 

### 3. 왜 Virtual Thread가 좋은가?

1. **OS 스레드 의존 해소와 수만 개 동시 요청 처리**
    - 기존 플랫폼 스레드는 OS 커널 스레드를 직접 사용하여 생성/컨텍스트 스위칭/스택 메모리 비용이 큼
    - 리눅스 환경 기준, 일반적으로 4GB RAM 기준 최대 4,096개 수준에서 안정적 운영이 어려움
    - Virtual Thread는 약 **1MB의 고정 스택 대신, 최소 256KB 미만의 동적 스택 사용** → **수십만 개 동시 생성 가능**
2. **블로킹 API에서의 병렬 처리 효율 향상**
    - JDBC, Socket, File I/O 등 대부분의 실무 API는 여전히 **블로킹 방식**
    - 기존에는 Netty, WebFlux, CompletableFuture 등 복잡한 비동기 처리 필요
    - Virtual Thread는 블로킹을 허용하면서도 **스레드 스케줄러가 자동으로 중단/복구 → CPU 점유율 최적화**
3. **실험 결과 기반 성능 비교**
    
    
    | 항목 | 플랫폼 스레드 | Virtual Thread |
    | --- | --- | --- |
    | 동시 스레드 수 | 약 2,000~4,000개 | 100,000개 이상 (테스트 기준) |
    | 메모리 사용량 | OS 스레드당 1MB+ | 평균 200KB 이하 |
    | 컨텍스트 스위칭 비용 | 커널 전환 발생 | JVM 내 사용자 모드 처리 (경량) |
    | 블로킹 I/O 처리 | 처리량 병목 발생 | 스레드 대기 후 즉시 복귀, 효율적 병렬 |

출처:

- [JEP 444 - Virtual Threads](https://openjdk.org/jeps/444)
- [JDK 21 런타임 성능 실험 결과 - JetBrains](https://blog.jetbrains.com/idea/2023/09/virtual-threads-in-jdk-21/)
- [Loom TechTalk by Ron Pressler (OpenJDK 리드)](https://www.youtube.com/watch?v=KUv8YVn0O5w)

4. **Leafresh에 주는 실제 효과**
    
    
    | 기능 | Virtual Thread 도입 효과 |
    | --- | --- |
    | 인증 제출 | 사용자 요청 수만큼 스레드 동시 처리 가능 |
    | 챗봇 피드백 | AI 요청 → 응답 대기 중에도 CPU 점유율 최소화 |
    | 타임딜, 알림 전송 | 수천 사용자 대상 전송 작업을 별도 큐 없이 처리 가능 |
    | 서버 리소스 관리 | 동시 요청 대비 **메모리 사용량 최소화**, GC 오버헤드 감소 |
    | 코드 유지보수 | 동기 코드 구조 유지로 진입 장벽 낮고, 테스트 용이 |

> 요약하면, Virtual Thread는 기존 구조보다 **개발은 단순하고**, **성능은 고도화된 기술 전환점**
> 

### 4. 처리 성능 및 개발 복잡도 비교

| 항목 | Java 8 - 17 | Java 21 |
| --- | --- | --- |
| 컨텍스트 스위칭 비용 | 높음 | 매우 낮음 |
| 메모리 사용량 | 많음 | 적음 |
| 스레드 생성 비용 | 높음 (OS 제한) | 매우 낮음 (JVM 관리) |
| 동시성 프로그래밍 | 복잡 (CompletableFuture, WebFlux) | Virtual Thread로 간결 (동기 코드 유지 가능) |
| Leafresh 적합도 | △ | O |

> Leafresh처럼 챌린지 인증, 알림 발송 등 **블로킹 작업이 포함된 고동시성 환경**에서는 Virtual Thread의 효용이 특히 큽니다.
> 

### 5. GC 비교 (GC Pause Time 중심)

| GC | 기본 대상 버전 | 특징 | 적합한 상황 |
| --- | --- | --- | --- |
| CMS | Java 8 | Deprecated | 실무에서 비권장 |
| G1 GC | Java 11 - 21 | 평균 STW 10~100ms, 병렬 처리 | 중대형 서비스 표준 |
| ZGC | Java 21 | STW < 1ms, 매우 짧은 Pause | 고동시성, 짧은 응답 지연 필요 시 |

> G1 GC는 Leafresh와 같이 기본적으로 짧고 안정적인 응답을 요구하는 서비스에 적합하고, ZGC는 타임딜, 인증 피크와 같은 고부하 시점 대응용으로 유연하게 전환이 가능합니다.
> 

출처: [Oracle GC 튜닝 가이드](https://docs.oracle.com/en/java/javase/21/gctuning/index.html)

### 6. Spring Boot 호환성

| Spring Boot | Java 8 | Java 11 | Java 17 | Java 21 |
| --- | --- | --- | --- | --- |
| 2.x | O | O | X | X |
| 3.x | X | O | O | O |

| 도구/프레임워크 | Java 21 호환 여부 |
| --- | --- |
| Spring Boot 3.4.5 | O 공식 지원 |
| Spring Security 6.x | O |
| Gradle 8.x | O |
| Docker | O openjdk:21 이미지 사용 |
| AWS Lambda (Corretto 21) | O 지원 시작 |
| GCP App Engine, Cloud Run | O 지원됨 |

> Leafresh는 Spring Boot 3.4.5를 사용 중이므로, Java 17 이상 필요. **Spring 공식 문서에서도 Java 21을 적극 권장**
> 

### 7. 보안 업데이트 및 커뮤니티/레퍼런스

| 항목 | Java 21 |
| --- | --- |
| 보안 업데이트 | Oracle 기준 3개월마다 |
| 커뮤니티 활동 | 활발 (StackOverflow, GitHub, JetBrains, Spring) |
| 기술 레퍼런스 | 공식 JEP, 블로그, 실험 예시 풍부 |

> 실무 도입이 활발하며, **학습 자료/도입 사례/디버깅 팁이 풍부**하여 실 서비스 운영에도 적합
> 

### 8. 빌드 / 배포 환경 호환성

| 항목 | 호환성 |
| --- | --- |
| CI/CD (GitHub Actions) | jdk-version: '21' 설정 가능 |
| Docker | openjdk:21 공식 이미지 사용 가능 |
| AWS Lambda / ECS | Corretto 21 지원 |
| GCP Cloud Run / GKE | Java 21 지원 |

> Leafresh의 마이그레이션/테스트/배포 구조에서도 **전면 도입 가능한 상태**
> 

### 9. Leafresh 프로젝트 적합성 분석

| 항목 | Leafresh 기술 요구사항 | Java 21 적합성 |
| --- | --- | --- |
| 인증 처리 | 인증 서버 - AI 서버 간 고빈도 통신 | Virtual Thread로 병렬 처리 |
| 실시간 챗봇 | 유저-챗봇 메시지 상호작용 반복 | 블로킹 없이 스레드 관리 |
| 타임딜 | 고동시성, 짧은 응답 보장 | G1 GC 또는 ZGC 활용 |
| 유지보수 | 최신 기술 스택 요구 | 최신 LTS + Spring 3.x 호환 |

> Leafresh의 구조는 기본적으로 **다중 인증/챗봇 요청 + 캐시/알림 처리 + 정기성 피드백** 등 **고빈도 API 호출**이 발생하며, 이를 효율적으로 처리하기 위해 Java 21의 선택은 자연스럽고 타당합니다.
> 

### 10. 결론: Java 21이 Leafresh에 가장 적합한 이유

- Spring Boot 3.4.5 기반의 호환성과 최신 기능 사용을 위한 **LTS 유지성 보장**
- Virtual Thread 기반의 **수십만 동시 요청 처리 가능**
- G1 GC 또는 ZGC 선택 가능 → **GC pause로 인한 인증 타이밍 이슈 최소화**
- WebFlux 또는 복잡한 CompletableFuture 없이도 **비동기 처리 구조 구현 가능**
- **도구, 프레임워크, CI/CD, 클라우드와 완전 호환**
- JVM 커뮤니티의 **표준 흐름**에 맞춰 기술 선택 (Spring, Netflix, RedHat 등 Java 21 채택 중)

**참고 자료**

- [Oracle 공식 JDK 21 릴리스 노트](https://www.oracle.com/java/technologies/javase/21-relnote-issues.html)
- [Spring Boot 3.2 Release Note](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-3.2-Release-Notes)
- [Project Loom: Virtual Threads 소개](https://openjdk.org/projects/loom/)
- [ZGC vs G1GC 성능 비교](https://docs.oracle.com/en/java/javase/21/gctuning/index.html)
- [ZGC 공식 가이드](https://docs.oracle.com/en/java/javase/21/gctuning/index.html)
- [Java GC 메트릭 튜닝 사례 - 우아한형제들](https://techblog.woowahan.com/2663/)
- [LY Tech: Virtual Thread 도입 고려 사항](https://techblog.lycorp.co.jp/ko/about-java-virtual-thread-3)


---


## 백엔드 프레임워크 기술 검토 및 선정 - Spring Boot 3.4.5

### 1. 비교 대상 프레임워크 목록

| 프레임워크 | 주요 언어 |
| --- | --- |
| Spring Boot 3.4.5 | Java / Kotlin |
| Fast API | Python |
| Django | Python |
| NestJS | TypeScript (Node.js 기반) |
| Express | JavaScript (Node.js 기반) |
| Micronaut | Java / Kotlin / Groovy |

### 2. 숙련도 및 역량

| 항목 | Spring Boot | FastAPI / Django | NestJS / Express |
| --- | --- | --- | --- |
| 개발자 숙련도 | Java 기반 프로젝트 경험 다수<br>JPA, Redis, JWT 등 지식 보유 | Python 기반 (팀 내부 경험 부족) | Node.js 기반 (팀 내부 경험 부족) |
| IDE 지원 | IntelliJ, Spring Tool Suit 완벽 지원 | △ VS Code 위주 | △ VS Code 위주 |
| 커뮤니티 / 학습 자료 | StackOverflow, GitHub, 인프런 등 풍부 | O (FastAPI 급성장 중) | O (NestJS 문서 좋음) |

> 팀이 Java 기반에 익숙하고, 기존 프로젝트 경험도 Spring 중심이므로 러닝커브 없이 빠른 개발이 가능
> 

### 3. 트랜잭션 처리 및 DB 연동

| 항목 | Spring Boot | FastAPI / Django | NestJS / Express |
| --- | --- | --- | --- |
| 트랜잭션 제어 | `@Transactional`, propagation, rollback 등 세분화된 옵션 제공 | △ Django는 우수, FastAPI는 외부 ORM 사용 | △ TypeORM 수준 |
| ORM | Spring Data JPA, Hibernate, QueryDSL | Django ORM (장점), SQLAlchemy | TypeORM |
| DB 다중 연결 및 커넥션 풀 | HikariCP 기본 내장, 커넥션 풀 자동 관리 | GIL로 병렬 처리 한계 | △ node-pg, Prisma 수준 |

> Leafresh의 트랜잭션 중심 인증/구매/챌린지 기록 처리에 있어 **정교한 트랜잭션 제어가 필수** → Spring Boot가 우세
> 

### 4. 라이브러리, 테스트, 문서화 생태계

| 항목 | Spring Boot | FastAPI | NestJS |
| --- | --- | --- | --- |
| REST API 문서화 | Springdoc, Swagger 자동 연동 | Swagger 자동화 매우 강력 | Swagger 연동 |
| 테스트 환경 | JUnit 5, Mockito, RestAssured, Testcontainers 등 강력 | △ pytest는 빠르지만 통합은 별도 구성 필요 | O (Jest 기반 테스트) |
| 보안 라이브러리 | Spring Security, OAuth2, JWT 완비 | △ 직접 구성 필요 | O (Passport.js 존재) |
| 인증 전략 다양성 | 쿠키, 세션, 토큰, OAuth2, Redis + 블랙리스트 등 조합 가능 | △ 외부 플러그인 의존도 높음 | △ OAuth2 조합은 설정 복잡 |

> Spring Boot는 **보안 + 문서화 + 테스트 툴체인 통합도가 뛰어나며**, 실무에서 검증된 조합이 많음
> 

### 5. 성능 비교

| 기준 | Spring Boot | FastAPI | NestJS |
| --- | --- | --- | --- |
| 처리 성능 (RPS 기준) | △ 초당 2천~3천 요청 수준 (JVM 기반) | 초경량 비동기 구조 (Uvicorn + Starlette) | △ Node.js 싱글스레드 한계 |
| 부트 속도 | △ 느림 (Spring 특성상) | 빠름 | 빠름 |
| 메모리 사용량 | △ JVM 메모리 높음 | 경량 런타임 | 가벼움 |
| 확장성 | 레이어드 아키텍처 + AOP + 모듈 분리 용이 | △ 단일 서비스에 적합 | △ 대형 서비스에 설정 복잡도 증가 |

> 성능면에서 FastAPI가 빠르지만, Leafresh는 **I/O 바운드 + 인증 로직 중심의 트랜잭션 처리**가 핵심 → 실제로는 Spring Boot의 안정성과 확장성이 더 중요한 포인트
> 

### 6. Leafresh 프로젝트 적합성 분석

| 항목 | 요구사항 | Spring Boot 적합성 |
| --- | --- | --- |
| 인증 제출 | 인증 서버 → AI 서버 비동기 처리 | 트랜잭션 + Redis + 비동기 처리 조합 가능 |
| 챌린지 데이터 조회 | - JPA 기반 구조로 복잡한 관계 연동 필요 <br>- 카테고리, 키워드, 진행 상태 등 다양한 조건 기반의 동적 검색 및 페이징 처리 | Spring Data JPA + QueryDSL 조합으로 조건 기반 조회 최적화 가능 |
| 타임딜 구매 처리 | 시간 기반 상품 노출 및 선착순 구매에 대한 데이터 정합성과 응답 속도 보장 | 트랜잭션 + Redis Pub/Sub |
| 챗봇 피드백 | 병렬 메시징 + 실시간 응답 | Java 21의 Virtual Thread 기반으로 동기식 코드를 유지하면서도 비동기 처리 가능 |
| RESTful API | 명확한 리소스 기반 API 구조 + 자동화된 API 문서화 필요 | Spring Web MVC + Springdoc + REST Docs |
| 모니터링 / 배포 | 시스템 상태 점검, 메트릭 수집, 클라우드 연동 및 배포 자동화 | Spring Actuator + Micrometer + Prometheus + GCP/Cloud 연동에 최적화됨 |
| 기술 스택 확장성 | Kafka, WebSocket, Batch 등 향후 도입 고려 | Spring Cloud, Spring Batch, WebSocket 등 확장 라이브러리 풍부 |

### 7. 결론: Spring Boot 3.4.5를 선택한 이유

- 팀의 Java/Spring 기반 경험이 풍부해 러닝커브 없이 빠른 개발 투입 가능
- 인증, 타임딜, 구매 등 복잡한 트랜잭션 처리에 강점을 가지며 정합성 보장에 유리
- 인증, Redis, JPA, 테스트 등 실무에 검증된 라이브러리와 보안 생태계 활용 가능
- JUnit, Springdoc, Actuator 등 테스트·문서화·운영 도구가 통합된 생산성 높은 개발 환경 제공
- 멀티모듈 아키텍처, 배포 자동화, 모니터링 도구 연계를 통한 대규모 서비스 확장에 용이
- Virtual Thread 기반 I/O 처리와 인증 구조에 적합해 Leafresh의 핵심 기능과도 자연스럽게 맞물림

**참고자료**

- [Spring Boot 공식 문서](https://docs.spring.io/spring-boot/)
- [Spring Boot vs FastAPI: Architecture comparison](https://geekflare.com/spring-boot-vs-fastapi/)
- [Spring Boot Production-ready Features](https://docs.spring.io/spring-boot/docs/current/reference/html/actuator.html)
- [Micrometer + Spring Actuator](https://micrometer.io/docs)


---


## DB & 캐시 기술 검토 및 선정 - MySQL 8.0.41 & Redis

### 1. 비교 대상

| 구분 | 기술 | 분류 | 공식 문서 |
| --- | --- | --- | --- |
| MySQL 8.0.41 | RDBMS | 관계형 DB | [MySQL Docs](https://dev.mysql.com/doc/) |
| Redis | In-Memory Store | 캐시 / 메시지 브로커 | [Redis Docs](https://redis.io/docs) |
| PostgreSQL | RDBMS | 관계형 DB | [PostgreSQL Docs](https://www.postgresql.org/docs/) |
| MongoDB | NoSQL | 문서 기반 DB | [MongoDB Docs](https://www.mongodb.com/docs/) |
| DynamoDB | NoSQL | AWS 관리형 키-값 DB | [DynamoDB Docs](https://docs.aws.amazon.com/amazondynamodb/) |
| Memcached | In-Memory Store | 단순 캐시 | [Memcached](https://memcached.org/) |

### 2. 숙련도

| 항목 | MySQL | Redis | PostgreSQL | MongoDB | DynamoDB |
| --- | --- | --- | --- | --- | --- |
| 숙련도 | Spring + JPA 기반 프로젝트 경험 다수 | RedisTemplate, Pub/Sub 활용 경험 있음 | △ SQL 문법 상이 | 미사용 | 미사용 |

> MySQL과 Redis 모두 경험을 보유하고 있어 빠른 도입 및 안정적인 운용 가능
> 

### 3. 성능

| 항목 | MySQL | Redis | PostgreSQL | MongoDB | Memcached |
| --- | --- | --- | --- | --- | --- |
| 일반 쿼리 성능 | InnoDB 인덱스 최적화, 조인 성능 우수 | - | 고도화된 옵티마이저 | Index + 컬렉션 기반 조회 우수 | - |
| 읽기 속도 | △ 디스크 기반 (SSD 최적화 필요) | 메모리 기반으로 ns~μs 단위 응답 | △ | JSON 조회 속도 우수 | 단순 조회에 특화 |
| TPS (Transactions/sec) | 수천~만 TPS | 수십만 TPS 이상 ([출처](https://redis.io/docs/about/)) | 수천~만 TPS | 수천 TPS | 빠름 (단일 노드) |
| 실시간 처리 | △ 디스크 접근 기반 | 실시간 캐시, 랭킹, 세션 처리에 최적화 | △ | △ | 읽기 전용 캐시 처리 적합 |

> Redis는 인증 피드백, 좋아요 처리, 랭킹 캐시 등 **실시간 고속 처리**에 필수적이며, MySQL은 안정적 트랜잭션이 핵심인 도메인에 적합
> 

### 4. 데이터 모델링 복잡도

| 항목 | MySQL | Redis | PostgreSQL | MongoDB |
| --- | --- | --- | --- | --- |
| 정규화 구조 | 스키마 기반, 외래키, 제약 조건 모두 지원 | 단순 Key-Value 구조 | 복잡 스키마 + JSONB 지원 | 유연한 비정형 문서 저장 (비정규화 기반) |
| 관계 표현 | 다대다, 조인 구조 지원 | 직접 모델링 어려움 | 배열, 중첩 구조 등 표현 용이 | 컬렉션 중첩으로 일부 가능하나 느슨함 |

> Leafresh의 `회원 ↔ 챌린지 ↔ 인증 ↔ 상품` 간 구조처럼 **복잡한 정규화 관계가 필요한 경우 RDBMS가 절대적으로 유리**
> 

### 5. 확장성

| 항목 | MySQL | Redis | PostgreSQL | DynamoDB |
| --- | --- | --- | --- | --- |
| 수직 확장 | 성능 튜닝 및 인프라 확장 쉬움 | 메모리 기반 수직 확장 유리 | 튜닝 범위 넓음 | AWS 관리형 확장 자동 |
| 수평 확장 | △ GTID 복제 및 샤딩 필요 | Redis Cluster, Pub/Sub로 손쉬운 확장 | △ Logical replication 기반 | 자동 파티셔닝 및 스케일아웃 |
| 클러스터링 | Group Replication / Multi-Master ([출처](https://dev.mysql.com/doc/refman/8.0/en/group-replication.html)) | Sentinel, Cluster 모드 ([출처](https://redis.io/docs/management/scaling/)) | Streaming Replication | 기본 제공 |

> Redis는 수평 확장을 전제로 한 구조(Pub/Sub, 분산 캐시) 지원으로 **실시간 서비스 확장에 유리**
> 

### 6. 가용성 & 장애 복구

| 항목 | MySQL | Redis | PostgreSQL | DynamoDB |
| --- | --- | --- | --- | --- |
| 장애 복구 | Binary Log + 복제 기반 | Sentinel 기반 자동 failover | Slot 복제 | AWS 내부 복구 자동 |
| 고가용성 구성 | Multi-AZ / Failover 구성 가능 | Redis Sentinel / Cluster 모드 | Logical Streaming 가능 | 기본 제공 |

> Redis는 Sentinel + Cluster 구성 시 **장애 자동 전환**이 가능하고, MySQL은 GTID 기반 복제로 **데이터 무손실 복구 가능**
> 

### 7. 트랜잭션 요구

| 항목 | MySQL | Redis | PostgreSQL | MongoDB |
| --- | --- | --- | --- | --- |
| 트랜잭션 지원 | 완전한 ACID 보장 | MULTI/EXEC, Lua 기반 원자성 보장 ([출처](https://redis.io/docs/manual/transactions/)) | ACID 지원 | 컬렉션 수준 트랜잭션 지원 |
| 정합성 | 높은 무결성 보장 | △ 보조적 용도에 적합 (원본 저장소로 부적합) | O | △ 기본은 eventual consistency |

> 상품 구매, 챌린지 인증과 같은 **핵심 로직은 MySQL에서 처리**하고, Redis는 실시간 응답/캐시 용도로 설계
> 

### 8. 운영 및 유지보수

| 항목 | MySQL | Redis | PostgreSQL | MongoDB |
| --- | --- | --- | --- | --- |
| 운영 경험 | 성숙된 RDBMS, 운영 사례 풍부 | Redis Insight, CLI 기반 운영 경험 다수 | △ 도구 다양 | △ Compass 등 사용 |
| 모니터링 | Prometheus, Percona, Cloud SQL | Redis Insight, Grafana 연동 (출처) | pgAdmin, Prometheus | Atlas UI, CloudWatch |
| 백업 전략 | Binary Log + 스냅샷 | RDB + AOF 방식, 스냅샷 가능 | WAL 기반 백업 | MongoDB Ops Mgr 사용 가능 |

### 9. 라이센스 및 도입 비용

| 항목 | MySQL | Redis | PostgreSQL | DynamoDB |
| --- | --- | --- | --- | --- |
| 라이선스 | GPL v2 (무료) ([출처](https://www.gnu.org/licenses/old-licenses/gpl-2.0.html)) | BSD / MIT (오픈소스) | 오픈소스 | X 종량제 과금 (AWS) |
| 상용화 지원 | Aurora MySQL, Cloud SQL 등 | Redis Enterprise 제공 | EDB, AWS RDS 지원 | AWS에서 제공 |

### 10. 결론: 왜 MySQL 8.0.41 & Redis 인가?

- 복잡한 엔티티 간 정규화 관계와 트랜잭션 중심의 Leafresh 도메인 특성에 따라 **MySQL 8.0.41은 안정적이고 확장 가능한 선택**
- 인증 피드백, 타임딜, 좋아요 수 등 **실시간 고성능 처리 요구**에 맞춰 **Redis의 캐시 및 Pub/Sub 구조**가 적합
- 두 기술 모두 **운영 경험이 풍부하고**, 공식 문서, 학습 자료, 커뮤니티가 많아 도입 리스크가 낮음
- 라이센스 이슈가 없고, 필요 시 Cloud SQL, Redis Enterprise 등으로 확장이 유연
- 향후 Redis를 통해 **블랙리스트 토큰 저장, 인기글 캐시, 시간 기반 이벤트 큐 처리 등 다양한 확장 방향을 확보**할 수 있음

**참고 문서**

- [MySQL 8.0 Documentation](https://dev.mysql.com/doc/)
- [Redis Architecture & Docs](https://redis.io/docs/)
- [MySQL InnoDB Transactions](https://dev.mysql.com/doc/refman/8.0/en/innodb-transactions.html)
- [Redis Sentinel](https://redis.io/docs/management/sentinel/)
- [MongoDB Transactions](https://www.mongodb.com/docs/manual/core/transactions/)


---


## 비동기 응답 방식 기술 검토 및 선정 - SSE (Server-Sent Events)

### 1. 선정 배경

- MVP 단계에서는 Long Polling으로 구현하였으나, 지속적인 요청 비용과 구현 복잡도 증가로 인해 **SSE로의 전환**을 결정
- WebSocket은 프로젝트 구조 상 **양방향 소통이 필요하지 않으며**, 인프라 부담이 크고 브라우저 호환성 측면에서도 적절하지 않아 제외

### 2. 기술 비교 표

| 항목 | SSE(Server-Sent Events) | Long Polling | WebSocket |
| --- | --- | --- | --- |
| 1. 통신 방향성 | 단방향 (Server → Client) | 단방향 (FE 요청 기반) | 양방향 (Client ↔ Server) |
| 2. 브라우저 / 네트워크 호환성 | 대부분 브라우저 지원(IE 제외, caniuse) | 광범위 지원 | Proxy, 방화벽, HTTP/2와 충돌 가능성 있음 |
| 3. 성능 및 확장성 | HTTP Keep-Alive 활용, 커넥션 하나 유지 | 지속적인 재요청으로 부하 발생 | 커넥션 수 증가에 따른 리소스 부담 |
| 4. 서버 구현 복잡도 | 간단 (텍스트 스트림 전송) | △ 매 요청마다 처리 및 대기 필요 | 핸드셰이크, 핑/퐁 등 복잡 |
| 5. 재연결 처리 | 자동 재연결 지원 (Last-Event-ID 사용) | 수동 처리 필요 | 별도 구현 필요 |
| 6. 클라이언트 구현 난이도 | EventSource 한 줄로 가능 | △ 반복 요청 로직 필요 | 소켓 연결/이벤트 관리 필요 |
| 7. 전송 방식 / 데이터 포맷 | UTF-8 Text 기반, JSON 전송 가능 | 자유로움 (JSON 등) | 자유로움 (이진, JSON 등) |
| 8. HTTP/2, HTTP/3 호환성 | △ HTTP/2에선 제한 존재→ 대부분 1.1 사용 | 표준 HTTP 기반 | HTTP/2 호환성 이슈 존재 |
| 9. 사용 시나리오 적합성 | 인증 결과, 챗봇 응답, 피드백 알림 등 단방향 이벤트 중심 | 짧은 대기시간엔 불필요한 부하 | 실시간 채팅/게임처럼 상호 이벤트 필요 시 |
| 10. 팀 숙련도 / 인프라 부담 | Java + Spring MVC/Security에서 간단하게 지원 (SseEmitter) | 기본 구현 가능하나 비효율 | 유지비용 높고 프록시 대응 필요 |

### 3. 왜 WebSocket은 선택하지 않았는가?

> “지속적인 FE → BE 요청이 필요하지 않다”는 서비스 기획 구조 상, 양방향 통신은 과도한 오버엔지니어링
> 
- 실시간 상호작용이 아닌 **단방향 알림/응답 구조**에 WebSocket은 오히려 과도한 연결 유지 비용 발생
- Spring Security 기반 인증 흐름과의 통합이 어렵고, Redis Pub/Sub 등 다른 비동기 시스템과도 잘 맞지 않음

### 4. 왜 Long Polling → SSE로 전환했는가?

| 구분 | 설명 |
| --- | --- |
| MVP 단계의 Long Polling | FE/BE가 지속적으로 요청-응답을 주고받는 구조. 구현은 간단하지만 성능과 유지 비용이 높음 |
| SSE 전환 이유 | AI 응답이나 피드백처럼 서버 이벤트 발생 시점에만 클라이언트에 응답 전송 가능. HTTP 연결 유지 방식이라 부하가 낮고, 클라이언트 구현도 간단 |

### 5. 사용 시나리오 정리

| 기능 | 요청 로직 | 응답 방식 | 방식 결정 이유 |
| --- | --- | --- | --- |
| 챗봇 응답 | FE → BE → AI | AI → BE → FE (SSE) | AI 응답에 시간이 걸릴 수 있어 SSE로 비동기 알림 |
| 인증 이미지 업로드 | FE → BE → AI | AI → BE → FE (SSE) | 이미지 처리 완료 후 알림 필요 |
| 단체 챌린지 생성 검열 | FE → BE → AI | AI → BE → FE (POST) | 단계적 흐름, 사용자 기다림 UX가 자연스러움 |
| 피드백 요청 | FE → BE → AI | AI → BE → FE (SSE) | 처리 완료 시점 알림 UI 제공이 목적 |

### 6. 결론: SSE(Server-Sent Events) 선정 이유

- Leafresh 서비스 구조는 **단방향 서버 → 클라이언트 알림 구조가 대부분**
- 실시간성이 필요한 피드백, 챗봇, 이미지 검증 응답 등은 **서버 이벤트 기반 응답**이 적합
- SSE는 **브라우저 표준 지원**, **Spring에서 쉽게 구현**, **비용 낮고 유지보수 유리**
- 반면 WebSocket은 **복잡한 인프라와 보안 설정**, Long Polling은 **지속 요청 비용**으로 비효율적

> 따라서, Leafresh 프로젝트에서는 MVP 이후 Long Polling → SSE로 전환하는 방향이 성능, 유지보수, 구조 측면에서 가장 합리적이라고 판단하였습니다.
> 

**참고 문서**

- [MDN: Server-Sent Events](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events)
- [caniuse – EventSource 브라우저 호환성](https://caniuse.com/eventsource)
- [HTML Living Standard – SSE](https://html.spec.whatwg.org/multipage/server-sent-events.html)


---


## 메시지 큐 기술 검토 및 선정 - Redis Pub/Sub + AWS SQS

### 1. 메시지 큐가 필요한 기능

| 기능 | 메시지 큐 필요 여부 | 설명 |
| --- | --- | --- |
| AI 챗봇 응답 | X | 응답 시간이 짧고, 동기 처리 가능 |
| 타임딜 구매 요청 처리 | O | 다수 사용자의 **동시성 제어 + 신속 반응 + 정확한 처리** 모두 필요 |

### 2. 선택한 구조

> "Redis Pub/Sub + AWS SQS"의 조합을 통해 실시간성과 신뢰성을 분리함
> 

| 구성 요소 | 역할 | 보장 수준 |
| --- | --- | --- |
| Redis Pub/Sub | 실시간 반응 처리 (ex. 알림, 실시간 UI) | 빠르지만 비영속 (유실 가능) |
| AWS SQS (FIFO 큐) | 안정적 처리 큐 (구매 확정, 재고 차감 등) | 순서 보장 + 중복 방지 + 재시도 지원 |

### 3. 기술별 비교

| 항목 | Redis Pub/Sub | AWS SQS | RabbitMQ | Apache Kafka |
| --- | --- | --- | --- | --- |
| 1. 메시지 전달 보장 | 보장 안됨 (구독자 없으면 유실) | At-least-once / Exactly-once (FIFO 큐) | 메시지 보관 후 전달 (Ack 기반) | At-least / Exactly-once (트랜잭션 지원) |
| 2. 내결함성 / 유실 대응 | 없음 (복구 불가) | DLQ + 재시도 정책 내장 | Ack + DLQ 구성 가능 | 브로커 장애 시 리플리케이션 |
| 3. 처리량 / TPS | 수십만 TPS 이상 (in-memory) | 수천~수만 TPS (비동기 처리) | △ 중간 (큐별 설정 의존) | 초당 수백만 메시지 (대용량 적합) |
| 4. 아키텍처 복잡도 | 매우 단순, 설치 불필요 | 관리형, 인프라 부담 없음 | 브로커/큐 구성 필요 | Zookeeper + 복잡한 운영 필요 |
| 5. 지연 허용 / 실시간성 | 매우 짧음 (μs~ms) | △ 수십~수백 ms (비동기) | 빠름 (즉시 소비 가능) | △ 배치/로그 중심 |
| 6. 확장성 | △ Redis Cluster 필요 | 무제한 확장 (서버리스) | △ 노드 수 제한 있음 | 파티션 기반 수평 확장 |
| 7. 팀 기술 숙련도 | Redis 경험 풍부 | AWS 경험 풍부, Spring 연동 가능 | 미사용 | Kafka 운영 경험 부족 |

### 4. 선정 배경 요약

| 기준 | Redis Pub/Sub | AWS SQS |
| --- | --- | --- |
| 실시간 반응성 | 클릭 즉시 알림 전송 / 로딩 표시 등 | 지연 있음 |
| 신뢰성 및 보존 | 미보장 | FIFO + DLQ + Retry 정책 |
| 적용 시점 | 사용자 상호작용 발생 직후 빠르게 반응 | 백엔드에서 순차적으로 예약 확정, 재고 차감 등 처리 |
| 운영 효율성 | Redis 인프라 활용 | 완전관리형, 운영 부담 없음 |
| 성장 확장성 | 단일 노드로 시작 → 필요 시 Redis Cluster | 수평 확장 자동 지원 |

> Redis는 빠르지만 휘발성
> 
> 
> SQS는 느리지만 안정적
> 
> 이 두 가지를 조합하면 실시간 UX + 트랜잭션 안전성 둘 다 확보 가능
> 

### 5. 실제 사용 시나리오 (타임딜)

![image](https://github.com/user-attachments/assets/af43956c-bc21-49d6-8b9f-21f702567198)

```
[1] 사용자가 나뭇잎 상점의 타임딜 상품 카드(11번)를 클릭함
  ↓
[2] "구매하시겠습니까?" 모달(7번)이 표시됨
  ↓
[3] 사용자가 '확인'을 클릭
  ↓
[4] 서버는 Redis Pub/Sub을 통해 내부 이벤트(상품 구매 요청 이벤트)를 실시간 브로드캐스트
     → 예: 관리자 알림, 프론트 UI 상태 업데이트 등 즉각 반응
  ↓
[5] 동시에 구매 요청 메시지를 AWS SQS(FIFO 큐)에 전송 (구매 확정 로직 큐)
  ↓
[6] SQS Consumer가 메시지를 수신 → 비즈니스 로직 실행
     → 순서대로 예약 처리, 나뭇잎 차감, 재고 차감, 중복 구매 방지
  ↓
[7] 처리 결과(성공/실패)는 DB에 기록됨
     → 실패 사유: 잔여 나뭇잎 부족, 재고 부족 등
  ↓
[8] 구매 결과에 따라 프론트에 구매 결과 모달 표시 (SSE 활용 가능)
     → 예: "나뭇잎이 부족합니다", "재고가 없습니다", "구매 완료되었습니다" 등 (7번 영역)
```

> Redis = 사용자 체감 응답 속도 확보
> 
> 
> SQS = **정확하고 순차적인 비즈니스 로직 실행**
> 

### 6. 시스템 역할 정리

| 구성 요소 | 역할 |
| --- | --- |
| Redis Pub/Sub | 구매 요청 발생 시, 서버 내부 알림 / 비동기 UI 반응 트리거 |
| AWS SQS (FIFO) | 구매 요청 처리의 정확성가 순차성 보장 (재고/나뭇잎 재화 처리) |
| SQS Consumer | 비즈니스 로직 실행: 재고 확인 → 결제 처리 → DB 기록 |
| DB | 구매 기록, 잔여 재고, 사용자 잔여 나뭇잎 등 상태 저장 |
| SSE (옵션) | 구매 완료 여부를 프론트에 즉시 알림 전송 (모달 표시) |

> 사용자 클릭 이후의 체감 반응은 Redis Pub/Sub을 통해 즉시 이루어지며,
> 
> 
> 실제 구매 확정 및 재고/나뭇잎 차감 등의 중요한 처리는 AWS SQS를 통해 안정적으로 실행됩니다.
> 
> 구매 결과는 모달 또는 SSE를 통해 사용자에게 안내됩니다.
> 

### 7. 메시지 유실 보완 전략

#### Redis Pub/Sub 측 - 비영속성 보완

| 전략 | 설명 |
| --- | --- |
| Pub 후 SQS에도 동시 전송 (Dual Publish) | Redis는 실시간 반응용이므로 반드시 SQS에 중복 발행하여 주요 처리는 보존 가능하도록 처리 |
| Pub 후 저장형 로그 기록(Optional) | 주요 이벤트를 DB 또는 로그 저장소에 저장 → Redis 수신 실패 시 사후 추적 가능 |
| 구독자 연결 상태 확인 | psubscribe 기반으로 구독 중단 여부 모니터링하여 실시간 오류 감지 |
| 알림 메시지는 재처리 불필요한 구조 유지 | 실시간 알림 용도의 메시지는 유실되어도 트랜잭션 영향이 없도록 **비핵심 처리로 설계** |

> Redis는 기본적으로 “Best Effort Delivery”이기 때문에, **중요 로직은 반드시 SQS나 DB로 이중화**해야 안정성 확보 가능
> 

#### AWS SQS 측 - 내결함성과 재처리 보완

| 전략 | 설명 |
| --- | --- |
| Dead Letter Queue (DLQ) | 메시지 소비 실패가 일정 횟수 이상 반복될 경우 DLQ로 이동 → 로그 분석 및 복구 작업 가능 |
| 지수 백오프 (Exponential Backoff) | 일시적 오류 발생 시, 재시도 간격을 점차 늘리며 서버 부하를 줄이고 자동 재처리 유도예: 1s → 2s → 4s → 8s ... |
| Message Visibility Timeout 설정 | Consumer가 처리 중 실패했을 경우 메시지를 다시 대기열로 복귀시키는 시간 설정→ 실패 시 재시도 보장 가능 |
| 중복 방지 (Deduplication ID) | FIFO 큐에서 MessageDeduplicationId를 활용하면 중복 처리를 자동으로 방지할 수 있음 |
| 처리 결과 영속화 후 삭제 (At-least-once 보장) | Consumer는 메시지를 완전히 처리한 후에만 deleteMessage() 호출 → 미처리 메시지는 자동 재전송됨 |

> SQS는 메시지를 유실하지 않도록 기본적으로 **At-least-once 전략**을 제공하며, 이를 **정확한 1회 처리로 만들기 위해** 위 전략들이 적용됩니다.
> 

#### 통합 흐름 보완 요약

| 단계 | 보완 전략 |
| --- | --- |
| [1] Redis 전송 | Redis는 빠르지만 휘발성 → SQS로 동시 발송하여 유실 방지 |
| [2] Redis 수신 실패 | 알림 성 메시지는 재처리 불필요한 구조로 설계하거나, 로그 보존 |
| [3] SQS 전송 | 전송 응답 확인 로직 적용 (예외 발생 시 재시도) |
| [4] SQS 소비 실패 | DLQ + Retry 정책으로 자동 복구 |
| [5] 처리 실패 | 처리 중 예외 시 백오프 재시도 + 메시지 가시성 연장 |
| [6] 중복 요청 방지 | Deduplication ID로 정확한 1회 처리 보장 |
| [7] 처리 후 삭제 | DB 처리 성공 시에만 SQS 메시지 삭제 진행 |

#### 결론: Leafresh 메시징 시스템의 안정성 확보 요약

- **실시간 UX 보장**: Redis Pub/Sub → 빠른 반응 제공
- **정확성 보장**: AWS SQS → 순차적/재시도/중복방지 처리 가능
- **유실 방지**: SQS 기본 정책 + DLQ + 백오프 + Deduplication
- **프로그래밍 방식 대응**: Redis는 `publish` + `subscribe`, SQS는 Spring 기반 `@SqsListener`로 처리

### 8. Kafka & RabbitMQ 제외 이유

| 기술 | 제외 사유 |
| --- | --- |
| Kafka | 과도한 인프라 구성 (Zookeeper, 파티션 등), 운영 경험 없음, 메시지 크기와 양이 상대적으로 작음 |
| RabbitMQ | 설치/운영 필요, Spring 연동은 가능하지만 DLQ 구성 복잡, SQS와 비교 시 클라우드 기반 운영 효율성 낮음 |

### 9. 결론: Redis Pub/Sub + AWS SQS 선정 이유

Leafresh의 타임딜 처리 구조는 **신속한 사용자 피드백(실시간 UX)** 과 **정확한 예약 처리(비즈니스 신뢰성)** 이 동시에 요구됨.

- Redis Pub/Sub은 **고속 트리거**, SQS는 **정확한 처리 보장 큐**로 역할 분리
- Kafka, RabbitMQ는 **현재 구조와 팀 상황에 과도한 도입 비용과 학습 곡선**
- Redis와 SQS 모두 **운영 경험과 생태계, Spring 연동 환경이 준비되어 있어 안정적**

→ Leafresh에 가장 적합한 메시징 조합은 **Redis Pub/Sub + AWS SQS**

**참고 문서**

- [Redis Pub/Sub](https://redis.io/docs/interact/pubsub/)
- [AWS SQS 공식 문서](https://docs.aws.amazon.com/sqs/index.html)
- [SQS FIFO 큐 소개](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/FIFO-queues.html)
- [Spring Cloud AWS - SQS 연동](https://docs.awspring.io/spring-cloud-aws/docs/current/reference/html/index.html#sqs)
- [Kafka Documentation](https://kafka.apache.org/documentation/)
- [RabbitMQ Concepts](https://www.rabbitmq.com/tutorials/tutorial-one-python.html)
- [AWS SQS - Message Lifecycle](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-how-it-works.html)
- [AWS SQS FIFO Queue Deduplication](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/FIFO-queues-exactly-once-processing.html)
- [AWS SQS DLQ 구성 방법](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html)
- [Redis Pub/Sub Docs](https://redis.io/docs/interact/pubsub/)


---


## 소셜 로그인 인증 방식 기술 검토 및 선정 - 하이브리드 방식 (OAuth 2.0 + 자체 JWT 발급)

### 1. 개요

Leafresh 프로젝트는 **카카오 소셜 로그인 이후, 자체 서버에서 JWT를 발급하는 하이브리드 인증 구조**를 채택했습니다. 이는 단순한 OAuth 의존 방식 또는 자체 로그인만으로는 **유연성과 확장성, 사용자 경험**을 동시에 만족하기 어렵기 때문입니다.

### 2. 비교 대상

| 인증 방식 | 개요 |
| --- | --- |
| OAuth 1.0a | 서명 기반 인증 방식. 토큰 요청 시마다 요청 서명 필요. 복잡하지만 보안성 높음 |
| OAuth 2.0 | 현재 대부분의 소셜 로그인에서 채택. 액세스 토큰 기반 인증, 구성 간단 |
| JWT 단독 | 자체 회원가입/로그인 후 서버가 Access / Refresh JWT 발급 및 인증 관리 |
| OAuth 2.0 + JWT (하이브리드) | 소셜 인증은 OAuth2.0으로, 이후 자체 JWT 발급으로 서버 주도 인증 제어 |

### 3. 항목별 기술 비교

| 항목 | OAuth 1.0a | OAuth 2.0 | JWT 단독 | OAuth 2.0 + JWT (하이브리드) |
| --- | --- | --- | --- | --- |
| 1. 도입 난이도 / 구현 복잡성 | 서명 계산 및 파라미터 암호화 필요→ 매우 복잡 | ◐ 상대적으로 간단하지만 액세스 토큰 외부 저장 필요 | ◐ 회원가입/로그인/토큰 발급 로직 직접 구현 필요 | Spring Security + OAuth2 Client + JWT 조합으로 안정 구현 가능 |
| 2. 인증 흐름 다양성 | X 자체 계정 없음, 외부 제공자 연동만 가능 | ◐ 소셜 인증 전용 (카카오, 구글 등) | X 자체 계정만 가능, 소셜 확장 불편 | 소셜 인증 기반 + 자체 토큰 기반 인증 모두 가능 |
| 3. 보안 모델 / 유지 방식 | 요청 서명 기반, 중간자 공격에 강함 | ◐ HTTPS 의존, Access Token 탈취 위험 존재 | ◐ 서버 서명 기반. Refresh Token 재발급 구조 필요 | OAuth 인증 이후 토큰은 자체 생성/통제→ Redis 기반 블랙리스트 등 대응 유연 |
| 4. API 제공 측 / 생태계 지원 | 거의 종료됨 (트위터만 제한적 사용) | Google, Kakao 등 주요 소셜 플랫폼 공식 지원 | ◐ 자체 시스템 전용 | OAuth 기반 생태계 + JWT 표준 기술 모두 사용 가능 |
| 5. 하이브리드 구조 적합성 | X 내부에서 토큰 제어 불가 | X 자체 API 인증 흐름과 분리됨 | X 소셜 로그인 연동 구조와 충돌 가능 | 로그인은 소셜로, 이후 인증은 자체 토큰으로 구성 가능 |
| 6. 성능 / 처리 속도 | 요청마다 서명 계산 → 느림 | ◐ 외부 API 요청 시 지연 발생 | 모든 인증 자체 처리, 빠름 | 로그인 이후는 JWT 기반으로 빠르게 인증 처리 가능 |
| 7. 보안 우려 및 공격 대응 | 요청 자체에 서명 포함 → 위변조 방지 | Access Token 탈취 시 보안 위협 (서버 통제 어려움) | ◐ JWT 탈취 시 위험. 블랙리스트, 만료 등으로 대응 | 토큰 서명 + Redis 블랙리스트 조합<br>Refresh Token 주기적 회전 가능 |
| 항목 | OAuth 1.0a | OAuth 2.0 | JWT 단독 | OAuth 2.0 + JWT (하이브리드) |
| 1. 도입 난이도 / 구현 복잡성 | 서명 계산 및 파라미터 암호화 필요→ 매우 복잡 | ◐ 상대적으로 간단하지만 액세스 토큰 외부 저장 필요 | ◐ 회원가입/로그인/토큰 발급 로직 직접 구현 필요 | Spring Security + OAuth2 Client + JWT 조합으로 안정 구현 가능 |
| 2. 인증 흐름 다양성 | 자체 계정 없음, 외부 제공자 연동만 가능 | ◐ 소셜 인증 전용 (카카오, 구글 등) | 자체 계정만 가능, 소셜 확장 불편 | 소셜 인증 기반 + 자체 토큰 기반 인증 모두 가능 |
| 3. 보안 모델 / 유지 방식 | 요청 서명 기반, 중간자 공격에 강함 | ◐ HTTPS 의존, Access Token 탈취 위험 존재 | ◐ 서버 서명 기반. Refresh Token 재발급 구조 필요 | OAuth 인증 이후 토큰은 자체 생성/통제→ Redis 기반 블랙리스트 등 대응 유연 |
| 4. API 제공 측 / 생태계 지원 | 거의 종료됨 (트위터만 제한적 사용) | Google, Kakao 등 주요 소셜 플랫폼 공식 지원 | ◐ 자체 시스템 전용 | OAuth 기반 생태계 + JWT 표준 기술 모두 사용 가능 |
| 5. 하이브리드 구조 적합성 | 내부에서 토큰 제어 불가 | X 자체 API 인증 흐름과 분리됨 | X 소셜 로그인 연동 구조와 충돌 가능 | 로그인은 소셜로, 이후 인증은 자체 토큰으로 구성 가능 |
| 6. 성능 / 처리 속도 | 요청마다 서명 계산 → 느림 | ◐ 외부 API 요청 시 지연 발생 | 모든 인증 자체 처리, 빠름 | 로그인 이후는 JWT 기반으로 빠르게 인증 처리 가능 |
| 7. 보안 우려 및 공격 대응 | 요청 자체에 서명 포함 → 위변조 방지 | Access Token 탈취 시 보안 위협 (서버 통제 어려움) | ◐ JWT 탈취 시 위험. 블랙리스트, 만료 등으로 대응 | 토큰 서명 + Redis 블랙리스트 조합<br>Refresh Token 주기적 회전 가능 |

### 4. Leafresh 프로젝트 적합성 분석

| 요구사항 | OAuth 1.0 | OAuth 2.0 | JWT 단독 | OAuth2 + JWT |
| --- | --- | --- | --- | --- |
| 카카오 소셜 로그인 연동 | ✕ | O | ✕ | O |
| REST API 기반 인증 유지 | ✕ | ✕ (외부 토큰 직접 저장 불편) | O | O |
| 프론트 분리형 구조(SPA) | ✕ | ✕ | O | O |
| 서버 주도 인증 제어 | ✕ | ✕ | O | O |
| Refresh Token 기반 재발급 | ✕ | ✕ | O | O |
| Redis 기반 블랙리스트 처리 | ✕ | ✕ | O | O |
| 향후 인증 구조 확장 (자체 가입 등) | ✕ | ✕ | O | O |

### 5. 결론: 왜 OAuth 2.0 + JWT 하이브리드 방식인가?

Leafresh 프로젝트는 다음과 같은 요구를 만족해야 함:

- 카카오 소셜 로그인 지원
- 로그인 이후 자체 인증 관리(JWT 발급 및 검증)
- 프론트엔드 분리 구조에 적합한 stateless 인증 유지
- Redis 기반 블랙리스트, Refresh Token 회전 등 실무 보안 처리 필요
- 향후 Google 등 추가 소셜 로그인 또는 자체 계정 확장 가능성

> 이 모든 조건을 만족하는 구조는 OAuth 2.0 + JWT 하이브리드 인증 방식이 유일하며,
> 
> 
> 실제 Spring Security, OAuth2 Client, JWT 라이브러리 생태계에서도 **공식적으로 추천되는 패턴**입니다.
> 

**참고 자료**

- [Spring Security OAuth2 Login 공식 가이드](https://docs.spring.io/spring-security/reference/servlet/oauth2/login/index.html)
- [카카오 소셜 로그인 API 가이드](https://developers.kakao.com/docs/latest/ko/kakaologin/common)
- [JWT RFC 7519](https://datatracker.ietf.org/doc/html/rfc7519)
- [OWASP JWT Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/JSON_Web_Token_Cheat_Sheet_for_Java.html)
- [OAuth 1.0 RFC 5849](https://datatracker.ietf.org/doc/html/rfc5849)


---


## 이미지 저장소 기술 검토 및 선정 - GCP Cloud Storage & AWS S3

### 1. 성능 (속도, 지연시간)

| 항목 | GCP Cloud Storage | AWS S3 |
| --- | --- | --- |
| 업로드/다운로드 속도 | GCP 네트워크에서 매우 빠름 (특히 동일 리전에 배포된 경우) | AWS EC2, Lambda 등과 동일 리전일 경우 매우 빠름 |
| CDN 연동 | Cloud CDN 사용 (GCS와 자동 연동 가능) | CloudFront 사용, S3 연동 최적화 |
| 대용량 처리 | 대량 객체 업로드 성능 우수 (gcloud CLI 기준) | 멀티파트 업로드 기반으로 대형 파일 처리에 매우 최적화 |

> 실시간 이미지 로딩(프론트/UI)은 CloudFront 및 Cloud CDN 연동 시 안정적인 응답 속도를 제공
>
> **AI 서버에서의 다운로드 속도**는 배포 위치와 동일 리전 설정 여부에 크게 영향 받음

### 2. 요금 / 과금 구조

| 항목 | GCP Cloud Storage | AWS S3 |
| --- | --- | --- |
| 저장 요금 | 약 $0.026/GB/월 (Standard class 기준) | 약 $0.023/GB/월 (Standard) |
| PUT/GET 요청 요금 | PUT $0.005/1,000건GET $0.004/10,000건 | PUT $0.005/1,000건GET $0.0004/1,000건 |
| 데이터 전송(Egress) | 최초 1GB 무료, 이후 $0.12/GB (인터넷 전송 시) | 서울 리전 기준 $0.114/GB (인터넷 egress) |
| 무료 크레딧 | 학습자용 $300 제공 (12개월) | 프리티어 월 5GB 저장 + 20,000 GET + 2,000 PUT 무료 |

> 초기 개발 단계에서는 **GCP 무료 크레딧을 활용하여 테스트,**
> 
> 
> 실서비스 이전 시 **S3 프리티어 또는 요금제 맞춤 설정 필요**
> 

### 3. 접근성 및 사용 편의성

| 항목 | GCP Cloud Storage | AWS S3 |
| --- | --- | --- |
| 공개 URL 접근 | gsutil / 콘솔에서 "퍼블릭 URL" 설정 가능 | S3 버킷 또는 객체 별 ACL 설정 가능 |
| Presigned URL 발급 | Python/JavaScript SDK 또는 gcloud CLI로 가능 | Java, Node.js, Python 등에서 SDK로 쉽게 발급 |
| 프론트 접근 방식 | 서명된 URL or 퍼블릭 URL 접근 가능 | 동일 방식 지원 (React 등에서 사용 가능) |

> 두 플랫폼 모두 **비공개 업로드 후 Presigned URL 발급 방식**에 대응 가능
> 
> IAM 연동 또는 URL 유효시간 설정 등에서 **S3 SDK가 조금 더 직관적**
> 

### 4. 연동 복잡성 / SDK 지원

| 항목 | GCP Cloud Storage | AWS S3 |
| --- | --- | --- |
| 프론트 연동 | Presigned URL 발급 후 PUT/GET 요청 가능 | 동일 |
| AI 서버 연동 (Python) | google-cloud-storage 라이브러리 활용 | boto3 or aws-sdk 라이브러리 활용 |
| Presigned URL 발급 코드 | 상대적으로 문서가 적음 | 문서/튜토리얼/샘플 코드 풍부 |

> **Spring Boot 기반 백엔드**, **React 프론트**, **FastAPI AI 서버** 전부에서 S3 연동 경험과 레퍼런스가 더 많음
> 
> 
> GCP는 초기 도입이 쉬우나 커스터마이징이 적은 반면, **S3는 세밀한 제어가 더 용이**
> 

### 5. 보안 및 권한 관리

| 항목 | GCP Cloud Storage | AWS S3 |
| --- | --- | --- |
| IAM 역할 | Google IAM과 통합, 역할 기반 권한 설정 | IAM + 버킷 정책 + 객체 정책 병행 |
| Presigned URL 만료 설정 | 가능 (expiration) | 가능 (Expiration, ContentType, ACL 등 상세 설정 지원) |
| 비공개 기본 설정 | 버킷 기본 비공개, 객체 권한 개별 설정 가능 | 기본 비공개, 권한은 명시적 부여 필요 |

> Presigned URL 발급 → **URL 유효시간 설정 필수**
> 
> 
> AWS는 정교한 정책 제어(S3 버킷 정책, 객체 ACL)가 필요하나 학습해두면 탄력적 대응 가능
> 

### 6. 가용성 및 안정성

| 항목 | GCP Cloud Storage | AWS S3 |
| --- | --- | --- |
| 가용성 SLA | 99.9% (Multi-Region) | 99.99% (Standard) |
| 예기치 않은 장애 이력 | GCS는 일부 리전에서 간헐적 장애 기록 있음 | S3는 대규모 장애 이력 극히 적음 |
| 장기 저장 안정성 | 99.999999999% (11 9's) | 동일 수준 보장 (11 9's) |

> S3는 **대규모 서비스에서도 신뢰성 입증**,
> 
> 
> GCS도 안정적이나 **리전 선택 시 장애 히스토리 검토 필요**
> 

### 7. 멀티클라우드 전환 / 마이그레이션 용이성

| 항목 | GCP → AWS 마이그레이션 | 설명 |
| --- | --- | --- |
| URL 구조 | GCS: https://storage.googleapis.com/[bucket]/[object]S3: https://[bucket].s3.amazonaws.com/[object] | 형식이 달라 → 프론트에 추상화 계층(URL Formatter) 필요 |
| 업로드 방식 | 동일하게 Presigned URL 방식 적용 가능 | API 추상화 시 백엔드 변경만으로 전환 가능 |
| 이미지 이전 방식 | gsutil → AWS CLI or S3 Transfer Acceleration | CLI 스크립트로 대량 이전 가능 |

> 프론트와 AI 서버에서는 **StorageProvider 인터페이스 추상화**를 도입해 두 클라우드 전환에 유연하게 대응 가능
> 

### 8. 결론: GCP Cloud Storage + AWS S3 병행 사용 이유

- 개발 초기 단계에서는 **GCP 무료 크레딧을 활용해 비용 최소화**
- 실 서비스 배포 및 부하 테스트 단계에서는 **AWS S3로 마이그레이션하여 신뢰성과 확장성 확보**
- 이미지 저장 방식은 Presigned URL 방식으로 통일 → **멀티 클라우드 추상화 및 마이그레이션 대응 가능**

| 항목 | GCP Cloud Storage | AWS S3 |
| --- | --- | --- |
| 개발 초기 적합성 | 무료 크레딧 기반 실험/테스트에 적합 | △ 초과 시 비용 부담 있음 |
| 실서비스 확장성 | △ 일부 SDK 제한 / 문서 부족 | 고성능, 확장성, 튜토리얼 모두 우수 |
| 팀 사용 경험 | 프리미엄 과금 없이 빠른 실험 가능 | Spring, Python, React 등 연동 경험 풍부 |

> **Presigned URL 기반 구조 통합 설계**를 통해,
**프론트/AI 서버/백엔드가 클라우드 플랫폼에 독립적인 형태로 구현**될 수 있도록 구조화 예정
> 

**참고 문서**

- [GCP Cloud Storage 공식 문서](https://cloud.google.com/storage/docs)
- [AWS S3 공식 문서](https://docs.aws.amazon.com/s3/)
- [Spring Boot + S3 Presigned URL 발급](https://docs.aws.amazon.com/sdk-for-java/v1/developer-guide/examples-s3-presign.html)
- [GCP Presigned URL 발급 공식 가이드](https://cloud.google.com/storage/docs/access-control/signed-urls)
- [GCP Cloud Storage 요금표](https://cloud.google.com/storage/pricing)


---


## 백엔드 IDE 기술 검토 및 선정 - IntelliJ IDEA

### 1. 선정 배경

Leafresh 프로젝트는 Spring Boot 기반의 REST API 서버와 Redis, SQS 등 다양한 기술을 사용합니다.

**IntelliJ IDEA는 Java 및 Spring 개발에 최적화된 기능과 강력한 생산성 도구, 뛰어난 디버깅/리팩토링 도구**를 제공하기 때문에, 백엔드 개발의 **효율성과 안정성**을 고려하여 주 IDE로 선정하였습니다.

### 2. IDE 기술 비교

| 기준 | IntelliJ IDEA (Ultimate/Community) | VS Code | Eclipse |
| --- | --- | --- | --- |
| 1. 개발 생산성 | 자동완성, 리팩토링, 테스트 도구 매우 강력Spring 전용 기능 풍부 | △ Java 지원은 일부 확장 필요기본은 TypeScript, Node.js 중심 | ◐ 전통적 Java IDE이나 자동완성/디버깅은 IntelliJ에 비해 느림 |
| 2. 팀의 숙련도 / 친숙도 | Java/Spring 개발자 사이에서 사실상 표준
Spring Boot 설정 UI 친숙 | 프론트 개발자에 친숙
백엔드에서는 보조용으로 사용 가능 | ◐ 일부 Java 개발자에게 익숙 |
| 3. 플러그인 / 확장성 | Docker, Swagger, Redis, Lombok, Key Promoter 등 다양한 플러그인 | Prettier, ESLint 등 프론트 중심 확장 강점 | ◐ 플러그인 생태계는 있음, 최신 기술 연동은 느림 |
| 4. 협업 기능 | ◐ Code With Me로 공동 편집 지원(Live Share보단 기능 제한적) | Live Share 등 협업 강점 | 거의 없음 |
| 5. 성능 / 자원 사용량 | △ 상대적으로 무겁지만 최신 하드웨어에서는 쾌적M1 맥 최적화 지속 개선 중 | 가볍고 빠름 | 느리고 UI 반응 속도 낮음 |
| 6. 언어/프레임워크 지원 | Spring Boot, Spring Security, JPA, Redis 등 자동설정, 코드 네비게이션 우수 | △ Java, Spring 관련 플러그인은 존재하지만 기본 지원은 약함 | ◐ 전통적 Java 프로젝트에 최적화 |
| 7. 버전 관리 도구 연동 | GitHub, GitLab, Bitbucket 연동 우수브랜치 비교, Diff UI 우수 | Git 연동 편리 | ◐ Git 연동은 있지만 사용성은 떨어짐 |
| 8. 라이선스 및 비용 | Ultimate 유료
Community 무료
학생 인증 시 Ultimate 1년 무료 사용 가능 | 무료, MIT 오픈소스 | 무료 |
| 9. 운영 체제 호환성 | Mac / Windows / Linux 모두 최적화 지원 | 동일 | 동일 |

### 3. Leafresh에 IntelliJ가 적합한 이유

| 항목 | 요구사항 | IntelliJ 적합성 |
| --- | --- | --- |
| Spring Boot 개발 | 빠른 설정, 자동완성, 디버깅 필요 | Spring 전용 지원 탁월 |
| Redis, JPA, SQS 연동 | 다양한 플러그인과 통합 개발 환경 | 플러그인 생태계 우수 |
| 협업 / Git 연동 | GitHub 기반 브랜치 전략 + 팀 온보딩 | UI 기반 Git 브랜치 관리/리뷰 편리 |
| 테스트 주도 개발 | JUnit, Mock 테스트 편의성 | 자동 생성 + 통합 테스트 환경 우수 |
| 팀원 경험 | Java/Spring 기반 경험 보유자 중심 | IntelliJ 사용 경험 높음 |
| 운영 체제 | 팀원들이 Mac/Windows 혼용 | OS 호환성 문제 없음 |
| 예산 | 무료 툴 선호, 단 교육용은 예외 허용 | 학생 라이선스로 Ultimate 무료 사용 가능 |

### 4. 결론: IntelliJ IDEA 선정 이유

- Spring Boot 중심의 백엔드 개발 환경에 가장 최적화된 IDE
- 높은 **생산성, 자동완성, 디버깅/리팩토링 퀄리티**
- 팀원 대부분이 친숙하고 빠른 온보딩 가능
- **학생 인증을 통해 Ultimate 버전 무료 사용 가능**
- 운영 체제나 협업 환경에서도 **안정적인 연동성과 통일된 개발 경험 제공**

> → Leafresh 프로젝트의 백엔드 개발 IDE는 IntelliJ IDEA로 선정
> 

**참고 문서**

- [IntelliJ IDEA 공식 페이지](https://www.jetbrains.com/idea/)
- [Spring + IntelliJ 공식 가이드](https://spring.io/guides/gs/intellij-idea/)
- [JetBrains 학생 무료 라이선스 신청](https://www.jetbrains.com/community/education/#students)
- [Visual Studio Code Java Extension Pack](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-java-pack)


---


## 빌드 도구 기술 검토 및 선정 - Gradle

### 1. 성능 (빌드 속도)

| 항목 | Gradle | Maven | Ant | Bazel |
| --- | --- | --- | --- | --- |
| 증분 빌드 | 우수 (Task 기반 캐싱) | X 전체 빌드 반복 | X | 매우 빠름 (모든 빌드 캐싱) |
| 병렬 빌드 | 병렬 Task 실행 지원 | ◐ 일부 지원 | X | 고속 분산 빌드 |
| 캐싱 | 로컬/원격 캐시 지원 | X | X | 고성능 캐시 내장 |

> Gradle은 **다수의 모듈**을 갖는 프로젝트에서 **증분 빌드와 병렬 처리**로 빌드 시간을 획기적으로 단축시킬 수 있습니다.
> 
> 
> Leafresh 프로젝트는 멀티모듈 구조를 도입할 가능성이 있으므로 Gradle의 빌드 성능 최적화가 유리합니다.
> 

### 2. 표현력 / 문법 유연성

| 항목 | Gradle | Maven | Ant | Bazel |
| --- | --- | --- | --- | --- |
| 문법 | Groovy DSL / Kotlin DSL | XML | XML + Script | Starlark (Python 유사) |
| 선언 vs 절차 | 선언적 + 유연한 절차적 처리 | 선언적 (고정 구조) | 절차적 (비표준) | 선언적 |

> Gradle은 **Groovy/Kotlin 기반의 DSL**로 **조건 분기, 반복문, 함수형 구성**이 가능하여, 복잡한 멀티모듈 프로젝트나 동적 Task 설정이 필요한 환경에서 적합합니다.
> 

### 3. 개발자 숙련도 / 학습 곡선

| 항목 | Gradle | Maven | Ant | Bazel |
| --- | --- | --- | --- | --- |
| 학습 곡선 | ◐ 문법 자유도가 높아 초기 진입 장벽 존재 | 표준화된 XML → 빠른 온보딩 | 관리 어려움 | 실무에서 낮은 사용률 |
| 숙련도 (Leafresh 팀) | Spring 기반 프로젝트 경험 → Gradle 익숙 | ◐ 일부 경험 존재 | 사용 경험 없음 | 미사용 |

> Leafresh 팀은 **Spring Boot + Gradle 조합의 경험**을 보유하고 있어 도입 부담이 낮고, Gradle DSL 및 Task 구조에 익숙한 상태로 빠른 개발 착수 가능합니다.
> 

### 4. 의존성 관리 편의성

| 항목 | Gradle | Maven | Ant | Bazel |
| --- | --- | --- | --- | --- |
| BOM 지원 | `platform()` 기반 BOM 지원 | `import` 사용 | X 직접 관리 필요 | ◐ 정적 선언 |
| 버전 충돌 해소 | 우선순위 지정 가능 + ResolutionStrategy 제공 | 일부 제공 | X | X |
| 멀티모듈 관리 | `settings.gradle`로 관리 용이 | ◐ 비교적 복잡 | X | 내부 규칙 기반 처리 가능 |

> Gradle은 버전 충돌 해결 정책, BOM 연동, 의존성 그래프 시각화 도구 등이 강력하여 **다양한 외부 라이브러리와 실험적 의존성 설정에 유리합니다.**
> 

### 5. 자동화 및 확장성

| 항목 | Gradle | Maven | Ant | Bazel |
| --- | --- | --- | --- | --- |
| CI/CD 연동 | GitHub Actions, Jenkins 등에서 안정적 | 널리 사용 | ◐ 별도 설정 필요 |  |
| 커스텀 태스크 | Groovy/Kotlin 기반 유연한 정의 가능 | ◐ XML 기반 제한적 | 스크립트로 자유 구성 | 강력하나 복잡 |
| 플러그인 생태계 | spring-boot, jacoco, dokka 등 풍부 | 안정적 | X | ◐ 제한적 |

> Gradle은 CI/CD에서 Test Coverage, Lint, Doc 자동화 등 다수의 태스크를 모듈화할 수 있으며,
> 
> 
> 향후 **Build Scan, 테스트 분석 등 확장**에도 유리합니다.
> 

### 6. 멀티모듈 지원

| 항목 | Gradle | Maven | Ant | Bazel |
| --- | --- | --- | --- | --- |
| 모듈 선언 방식 | `settings.gradle`에서 명시 | `pom.xml` 계층 구조 | 직접 include 필요 | 정적 선언 기반 구성 |
| 공통 설정 공유 | rootProject / subproject 활용 가능 | ◐ 상속 방식으로 구성 |  | BUILD 파일 공유 |

> Leafresh의 기능별 백엔드 구조(예: 인증, 챌린지, 커뮤니티 등)로 나눌 경우, Gradle의 **멀티모듈 구조 지원은 의존성 공유, 테스트 범위 제한 등에 유리합니다.**
> 

### 7. 생태계 / 커뮤니티 / 문서화

| 항목 | Gradle | Maven | Ant | Bazel |
| --- | --- | --- | --- | --- |
| 문서화 | docs.gradle.org 공식문서 상세 | 방대함 | 노후화 | ◐ 구글 기반 |
| 실무 예제 | GitHub, Stack Overflow 다수 존재 | 풍부 | X | ◐ |
| Spring 연계 문서 | [spring.io/guides](https://spring.io/guides) 다수 Gradle 기반 | O | X | X |

> Spring 공식 문서, 인프런 강의, 오픈소스 예제 대부분이 Gradle 기반 → 실습 및 레퍼런스 확보 용이
> 

### 8. IDE 연동성

| 항목 | Gradle | Maven | Ant | Bazel |
| --- | --- | --- | --- | --- |
| IntelliJ 연동 | 기본 지원 (자동 프로젝트 인식, Run 설정 생성) | 안정적 | 수동 설정 필요 | ◐ 플러그인 필요 |
| VS Code 연동 | Java Extension Pack과 연동 가능 | O | X | ◐ Bazel Plugin 필요 |

> Leafresh는 IntelliJ 기반 개발 환경을 사용하므로, Gradle 연동 시 자동 의존성 인식, Build 설정, 테스트 실행이 원활합니다.
> 

### 9. 결론: Leafresh 프로젝트에 Gradle이 적합한 이유

- **Spring Boot + 멀티모듈** 구조에 적합한 빌드 성능과 유연성
- **기존 경험 기반** 빠른 온보딩과 오류 대응 가능
- **의존성, CI/CD 자동화, 플러그인 생태계** 측면에서 우위
- 향후 **Test Coverage, 문서화, Docker 연동 등 확장성 확보 용이**
- IntelliJ와 완벽한 연동 → **로컬 환경 설정 및 디버깅에 최적**

> ~~Leafresh는 기능별 구조로 확장될 예정이며,~~ Gradle은 초기 개발 속도는 물론, 운영 단계의 **유지보수성과 확장성 모두 확보할 수 있는 최적의 선택**입니다.
> 

**참고 문서**

- [Gradle 공식 문서](https://docs.gradle.org/current/userguide/userguide.html)
- [Spring Boot Gradle 가이드](https://docs.spring.io/spring-boot/docs/current/gradle-plugin/reference/html/)
- [Bazel 공식 소개](https://bazel.build/)


---


## 테스트 도구 기술 검토 및 선정

Leafresh는 기능 단위의 REST API, 인증 로직, 챌린지 등록/검증, 타임딜 등 **I/O 중심의 고빈도 요청 구조**를 가지고 있어 단위 테스트부터 성능/보안 테스트까지 **계층별 테스트 전략** 수립이 중요합니다.

테스트 도구는 아래 기준에 따라 선정했습니다.

### 1. 선정 기준 요약

| 기준 | 설명 |
| --- | --- |
| **검증 범위** | 단위 테스트부터 E2E, 성능, 보안까지 단계별 적용 가능성 |
| **팀의 숙련도** | 도구에 대한 경험과 학습 비용 고려 |
| **도구 신뢰성** | 유지보수 여부, 생태계, 커뮤니티 활성도 |
| **도입/연동 용이성** | Spring Boot, DB, CI/CD와의 연동 난이도 |
| **자동화 연계성** | GitHub Actions 등과의 통합 자동화 가능 여부 |
| **생산성 향상 기여도** | 테스트 품질, 디버깅 지원, 문서화 기여 |
| **리소스/성능** | 실행 속도, 병렬성, 테스트 환경 부담 |
| **보안/성능 테스트 확장성** | 비기능 요구사항 검증 가능 여부 |

### 2. 테스트 도구별 기술 검토

| 도구 | 검증 범위 | 숙련도 | 연동 용이성 | 자동화 연계성 | 기타 특이점 |
| --- | --- | --- | --- | --- | --- |
| **JUnit5** | 유닛 테스트 | Spring 기반에서 기본 사용 | Spring Boot Test와 통합 | GitHub Actions에서 바로 실행 가능 | - 테스트 가독성 높고, 반복 테스트/태깅 기능 우수 |
| **Mockito** | 유닛 테스트 | Mock 객체로 독립 테스트 구현 가능 | JUnit과 조합 쉬움 | 자동화 시 필수 도구 | - 의존성 분리를 통해 테스트 정확도 향상 |
| **TestContainers** | 통합 테스트 | ◐ 초기 진입장벽 있음 | Docker 기반 DB 환경 구성 | CI 환경에서도 컨테이너 자동 실행 | - 실 DB와 유사한 테스트 환경 재현 가능 |
| **Postman + Newman** | E2E 테스트 | 비개발자도 사용 가능 | CI 스크립트 연동 간단 | GitHub Actions에 바로 연계 | - RESTful 흐름 기반 사용자 시나리오 검증에 탁월 |
| **SonarLint / SonarQube** | 정적 분석 | IDE 연동 익숙함 | Gradle 플러그인 연동 쉬움 | PR 시 자동 정적 분석 가능 | - 코드 스멜, 취약점, 중복 탐지 가능 |
| **Spring REST Docs** | API 문서 검증 | ◐ 설정 필요 | ◐ AsciiDoc 기반 → 추가 학습 필요 | CI 연동 후 문서 자동 생성 가능 | - 요청/응답 기반의 **실행 결과 기반 문서화** 가능 |
| **JMeter / k6** | 성능 테스트 | ◐ UI/스크립트 경험 필요 | Docker 기반 또는 CLI 테스트 가능 | GitHub Actions에서 부하 테스트 가능 | - 동시 사용자, TPS, 지연률 등 부하 분석 가능 |
| **OWASP ZAP / Snyk** *(선택)* | 보안 테스트 | ◐ 사전 설정 필요 | 프록시 기반 웹 테스트 가능 | GitHub Actions용 플러그인 존재 | - 민감 정보 노출, XSS, CSRF 등 취약점 점검 가능 |

### 3. 선정 도구별 핵심 선정 이유 요약

| 선택 도구 | 선택 이유 |
| --- | --- |
| **JUnit5** | 테스트 문법 직관적, Spring Boot와의 호환성 최고 |
| **Mockito** | 서비스 레이어 테스트 시 의존성 분리, 동작 검증에 유리 |
| **TestContainers** | 실제 DB 환경을 컨테이너로 구성하여 통합 테스트 신뢰도 확보 |
| **Postman + Newman** | 비개발자도 작성 가능, GitHub Actions 연동 통한 E2E 테스트 자동화 |
| **SonarLint / SonarQube** | 코드 품질 사전 점검, 중복/스멜/버그를 개발 초기에 탐지 가능 |
| **Spring REST Docs** | API 문서 자동화, 요청/응답 기반으로 신뢰도 높은 문서 생성 가능 |
| **JMeter / k6** | 인증 API, 챌린지 등록 등 주요 엔드포인트에 대한 부하 테스트 |
| **OWASP ZAP** *(선택)* | 자동화된 기본 보안 검증 수행 가능 (CSRF, 민감정보 노출 등) |

### 4. 기술 선택에 따른 Leafresh 적용 전략

| 계층 | 도구 | 테스트 전략 |
| --- | --- | --- |
| 단위 테스트 | JUnit5, Mockito | 인증, 챌린지 서비스 로직의 유닛별 테스트 |
| 통합 테스트 | SpringBootTest + TestContainers | DB와 연동된 챌린지 등록/조회 흐름 테스트 |
| E2E 테스트 | Postman + Newman | 인증 → 챌린지 생성 → 응답 흐름 전반 테스트 |
| 정적 분석 | SonarLint / SonarQube | PR 시 정적 코드 검사 자동화 |
| API 문서화 | Spring REST Docs | API 테스트 기반 문서 자동 생성 |
| 성능 테스트 | JMeter, k6 | 타임딜, 인증 제출 등 트래픽 집중 API 대상 시나리오 검증 |
| 보안 테스트 | OWASP ZAP (선택) | 기초 보안 스캔 자동화 (Snyk 대안으로 활용 가능) |

### 5. 결론: Leafresh에 적합한 테스트 도구 조합

- **계층별 테스트 전략**을 구축할 수 있도록 **단위 → 통합 → E2E**의 전체 흐름 커버
- **Spring 기반에 익숙한 팀**이 빠르게 적용 가능한 프레임워크 우선
- **CI/CD 자동화 연계 가능성**을 고려하여 GitHub Actions와의 통합성 중시
- 품질(정적 분석) + 성능 + 보안까지 확장 가능한 **풀스택 테스트 구조 구축 가능**

**참고 자료**

- [JUnit 5 공식 문서](https://junit.org/junit5/docs/current/user-guide/)
- [TestContainers 공식 문서](https://www.testcontainers.org/)
- [Newman CLI 공식 문서](https://www.npmjs.com/package/newman)
- [SonarQube 공식 문서](https://docs.sonarsource.com/)
- [OWASP ZAP 공식 문서](https://www.zaproxy.org/)
- [Apache JMeter 공식](https://jmeter.apache.org/), [k6.io](https://k6.io/)


---


## API 문서화 도구 기술 검토 및 선정 - Spring REST Docs + Swagger(OpenAPI)

Leafresh 프로젝트는 인증/챌린지/타임딜 등 **명세 정확도**와 **프론트 실시간 협업성**이 동시에 중요한 구조입니다.

이에 따라 다음 두 도구를 조합하여 사용합니다.

- `Spring REST Docs`: **테스트 기반의 정확한 문서**
- `Swagger/OpenAPI`: **자동 생성 + UI 기반 협업 강화 도구**

### 1. 문서 신뢰도 (정확성)

| 도구 | 방식 | 신뢰도 평가 | 설명 |
| --- | --- | --- | --- |
| **Spring REST Docs** | 테스트 기반 | 매우 높음 | 실제 테스트 통과한 요청/응답을 기반으로 문서 생성 |
| **Swagger (OpenAPI)** | 명세 기반 | 중간 ◐ | 어노테이션 기반 자동화 → DTO 변경 반영 누락 우려 |
| **Postman** | 수동/기록 기반 | 낮음 | 수동 등록 또는 실행 기록 기반 → 변경 반영 어려움 |
| **Redoc** | Swagger Viewer | Swagger에 종속 ◐ | Swagger 명세에 따라 정확도 결정 |
| **Stoplight** | GUI 명세 편집 | 중간 ◐ | 정확도는 사용자의 입력 품질에 따라 달라짐 |
| **Slate** | Markdown 수동 작성 | 낮음 | 동기화 어려움, 수동 유지 필요 |
| **Apiary** | API Blueprint 기반 | 중간 ◐ | 별도 명세 기반 → 코드와 불일치 가능성 존재 |

> Leafresh는 실제 인증 흐름, 챌린지 제출 등 테스트 통과 기반 문서의 신뢰도가 필수이므로 REST Docs가 주축입니다.
> 

### 2. 개발 생산성 / 자동화 수준

| 도구 | 자동화 편의성 | 설명 |
| --- | --- | --- |
| **Swagger** | 매우 쉬움 | 어노테이션만 추가해도 자동 문서 생성 |
| **REST Docs** | ◐ 설정 필요 | JUnit + Asciidoctor 조합 필요하지만 자동화 가능 |
| **Postman** | ◐ 수동 + 일부 자동 | 요청 기록 → 문서로 변환 가능 |
| **Redoc** | Swagger 기반 자동 HTML 생성 | Swagger 기반이라 자동화 쉽고 정적 배포 가능 |
| **Slate** | 수동 작성 | 마크다운 기반 문서 유지가 번거로움 |
| **Stoplight** | GUI 기반 | Swagger GUI 툴처럼 빠른 문서화 가능 |
| **Apiary** | ◐ 스펙 중심 자동화 | 코드와 따로 관리되어 수동 보정 필요 |

> Swagger는 문서화 초기 속도가 빠르고, REST Docs는 실제 테스트 기반이기 때문에 둘의 병행 전략이 생산성과 정확성을 모두 확보합니다.
> 

### 3. UI 및 가독성

| 도구 | UI 가독성 | 설명 |
| --- | --- | --- |
| **Swagger UI** | 매우 우수 | Try it out, 명세 구조화, Live API 확인 가능 |
| **REST Docs** | ◐ 정적 HTML | 개발자용 스펙에 적합하지만 인터랙티브 UI는 아님 |
| **Redoc** | 우수 | Swagger 기반 인터랙티브 문서에 깔끔한 UI |
| **Stoplight** | GUI 우수 | API 시각화에 강함 |
| **Postman** | ◐ UX는 괜찮으나 문서화 측면에선 제한적 |  |
| **Slate** | 정적 사이트 | 외부 배포용 디자인 문서에 적합 |
| **Apiary** | 미려한 UI + 모킹 포함 | 디자인 드리븐 문서화에 적합 |

> Leafresh는 Swagger UI를 프론트 협업용으로, REST Docs를 스펙 명세용으로 사용해 실제 + UI 문서 분리 전략을 채택합니다.
> 

### 4. 테스트 통합 여부

| 도구 | 테스트 통합 | 설명 |
| --- | --- | --- |
| **REST Docs** | 테스트 기반 문서화 | 테스트 실패 시 문서도 갱신되지 않음 |
| **Swagger** | 없음 | 어노테이션 기반, 테스트와 무관 |
| **Postman** | ◐ 테스트 시나리오 구성은 가능 | 단위테스트와 직접 연결되진 않음 |
| **Redoc / Stoplight / Slate** | 없음 | 스펙 기반 또는 수동 작성이 대부분 |
| **Apiary** | 없음 | 설계 중심 도구 |

> Leafresh는 테스트 기반 개발을 채택하고 있어, REST Docs의 테스트 기반 문서화는 코드 신뢰도 강화에 필수입니다.
> 

### 5. 프론트 협업 용이성

| 도구 | 프론트 실사용 적합성 | 설명 |
| --- | --- | --- |
| **Swagger UI** | 매우 우수 | Try it 기능으로 실시간 테스트 가능 |
| **Redoc** | Swagger 기반 시각화 탁월 | 요청/응답 시각화 및 그룹화 |
| **REST Docs** | ◐ 정적 문서 제공 | 개발자 중심 스펙, 실사용엔 적절하지 않음 |
| **Postman** | 공유 쉬움 | 요청 공유/테스트에 유용 |
| **Slate / Apiary** | ◐ 인터랙티브 부족 / 외부 노출용 적합 |  |

> Swagger는 프론트와 QA가 실시간 확인 가능한 문서로, 협업 효율을 높입니다.
> 

### 6. 도구 숙련도 및 학습 곡선

| 도구 | 숙련도 평가 | 설명 |
| --- | --- | --- |
| **Swagger** | 대부분 팀에 익숙 | 사용 경험 많고, 문서 풍부 |
| **REST Docs** | ◐ Asciidoctor 학습 필요 | 초반 학습 필요, 이후 자동화 가능 |
| **Postman / Redoc** | GUI 기반 | 직관적, 빠른 학습 |
| **Slate** | ◐ GitHub Pages 연동 경험 필요 |  |
| **Apiary / Stoplight** | ◐ 별도 GUI와 포맷 학습 필요 |  |

> Swagger는 거의 모든 백엔드/프론트 개발자에게 익숙합니다. REST Docs도 Spring 환경에서 표준화되고 있어 학습 난이도는 낮은 편입니다.
> 

### 7. CI/CD 통합 가능성

| 도구 | 자동화 용이성 |
| --- | --- |
| **REST Docs** | Gradle + Asciidoctor로 문서 생성 자동화 가능 |
| **Swagger** | 자동 생성 → 정적 파일 배포 또는 Swagger UI |
| **Redoc** | Swagger → 정적 HTML 배포 가능 |
| **Postman** | Newman 통해 GitHub Actions에 연동 가능 |
| **Slate / Apiary** | ◐ GitHub Pages 연동 필요 / API Blueprint 필요 |

> Leafresh는 GitHub Actions를 활용 중이며, REST Docs는 Asciidoctor + HTML export,
> 
> 
> Swagger는 `springdoc-openapi`로 자동화 구성이 용이합니다.
> 

### 8. 버전 관리 및 확장성

| 도구 | 버전 관리 |
| --- | --- |
| **REST Docs** | 문서도 Git에 포함 → 변경 이력 추적 가능 |
| **Swagger** | ◐ Controller 기반 → 수동으로 분기 필요 |
| **Redoc / Postman** | ◐ 환경 기반 분기 가능하지만 제한적 |
| **Slate** | Git 기반 정적 페이지 버전 관리 |
| **Stoplight / Apiary** | ◐ UI 기반 → Git 연동 별도 필요 |

> Leafresh는 문서 스펙 자체도 PR 리뷰 대상이므로, 버전 이력 추적 가능한 REST Docs가 적합합니다.
> 

### 9. 결론: Leafresh에 가장 적합한 API 문서화 도구는 Spring REST Docs + Swagger(OpenAPI)

| 역할 | 도구 | 선정 이유 |
| --- | --- | --- |
| 명세 문서화 (스펙 기반) | **Spring REST Docs** | 테스트 기반 문서화 → 코드와 실제 동작 간 일치 보장 |
| 실시간 테스트 / 협업 | **Swagger (OpenAPI)** | 프론트/기획자가 실시간 확인 가능한 UI 문서 제공 |
| 배포 / 자동화 | **둘 다** | CI/CD 연동, 문서 이력 추적, Git 기반 정적 배포 모두 용이 |

> Leafresh는 정확한 API 명세 관리와 프론트 협업, 자동화 문서화를 모두 고려해야 하므로 **Spring REST Docs + Swagger 조합이 가장 현실적이고 신뢰도 높은 선택**입니다.
> 

**참고 자료**

- [Spring REST Docs 공식 문서](https://docs.spring.io/spring-restdocs/)
- [Swagger 공식 문서](https://swagger.io/docs/)
- [springdoc-openapi 가이드](https://springdoc.org/)
- [Redoc 공식 문서](https://redocly.com/docs/)
- [Postman + Newman Docs](https://learning.postman.com/docs/)