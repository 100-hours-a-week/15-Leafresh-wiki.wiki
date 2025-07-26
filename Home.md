# Leafresh 🌿 

### Date : 2025.03.31 ~ 2025.08.01 (4개월)

### [MVP 서비스 바로가기](https://leafresh.app/)

### [디스콰이엇에서 만나보기](https://disquiet.io/product/leafresh)
<br>

## 목차

- [프로젝트 소개](#프로젝트-소개) 
- [주요 기능](#주요-기능)
- [팀원 소개](#팀원-소개)
- [기술 스택](#기술-스택)
- [개발 일정](#개발-일정)
- [아키텍처 구조](#아키텍처-구조)
- [ERD](#ERD)
- [API](#API)
- [링크 정리](#Link)
- [하위 위키 보기](#하위-위키-보기)

<br>

## 프로젝트 소개
- 이름 : Leafresh
- 목표 : 일상 속 작은 행동 하나하나가 모여 누구나 쉽고 재밌게 지속 가능한 삶을 실천할 수 있도록 도움 제공
     > "당신의 행동이 지구에게 어떤 영향을 줄까요?" <br /> AI 기반 지속가능성 분석과 친환경 실천 유도를 위한 챌린지 및 커뮤니티 서비스
<br>

## 팀원 소개

이름 | 역할 | 주요 업무
-- | -- | --
kellyn.lee(이가은) | AI | 이미지 인증 및 텍스트 검열 모델 개발
mac.lee(이원호) | AI | 챗봇 및 사용자 피드백 모델 개발
izzy.lee(이주미) | CL | 자원 배포 및 관리, 인프라 자동화 
andrea.jeon(전찬호) | CL | 아키텍처 설계 및 인프라 자동화
noah.kim(김지호) | FE | 디자인, 프론트엔드 개발
huni.kwon(권상훈) | FE | 디자인, 프론트엔드 개발
wren.kim(김시은) | BE | DB·API 설계, 백엔드 전 개발
<br>

## 기술 스택

분류 | 기술
-- | -- 
FE | TypeScript 5, Next.js 15, Tanstack Query 5, Emotion 11, zustand 5, Chakra-UI 3, LucideIcon 0.488.0, pnpm 10, es-toolkit 1.35.0, date-fns 4.1.0, React-Hook-Form 7, zod 3, (Devdependencies: eslint 9, prettier 3, husky 9, Vitest 3.1.1, React Testing Library 16.3.0)
BE | Java 21, Spring Boot 3.4.5, MySQL 8.0.41, Redis (Jedis, RedisBloom), JPA (Hibernate), Spring Data JPA, QueryDSL, Spring Security, OAuth2 Client (Kakao Login), JWT, ShedLock, JUnit5, Mockito, Testcontainers, SigNoz
AI | python v3.12.7, Google Vertex AI SDK - Gemini-1.5-flash, FastAPI v0.115.8, uvicorn v0.34.0, LangChain v0.1.17, RAG, QdrantDB etc.
CL | Terraform, AWS (VPC, NAT Gateway, EC2, SQS, SNS, EKS, S3, Route53, ACM, ASG, ALB, IAM, RDS), GCP (GCE, GCS, Cloud DNS, Secret Manager, Pub/Sub, Cloud CDN, LB, MIG, IAM, Instance Template, Cloud SQL), K8s, Docker, Github Actions, ArgoCD, Helm, Prometheus, Grafana, Loki, Nginx 1.24.0, etc. 
<br>

## 주요 기능
- 개인 및 단체 챌린지 생성 및 참여 관리
- AI 챗봇 기반 맞춤형 챌린지 추천
- 환경 주제의 커뮤니티 게시판 제공
- 나뭇잎 상점 운영 및 타임딜 기능 제공
<br>

## 개발 일정
기간 | 주요 작업
-- | -- 
03/31 ~ 04/13 | 서비스 기획 및 기술 검토 : 인강 및 화면 설계서 & 기능 정의서
04/14 ~ 04/27 | 설계
04/28 ~ 05/11 | MVP 개발 
05/12 ~ 05/18 | 1차 배포 및 출시 : 5월 19일 배포 (디스콰이엇에 서비스 출시 홍보)
05/19 ~ 06/08 | 홍보 및 유지보수
06/09 ~ 06/15 | 업데이트 내용 추가 개발
06/16 ~ 06/22 | 2차 업데이트 : 6월 16일 (디스콰이엇에 서비스 v2 업데이트 홍보)
06/23 ~ 06/29 | 유지보수
06/30 ~ 07/06 | 업데이트 내용 추가 개발
07/07 ~ 07/13 | 3차 업데이트 : (디스콰이엇에 서비스 v3 업데이트 홍보)
07/14 ~ 07/20 | 유지보수
07/21 ~ 07/27 | 업데이트 내용 추가 개발
07/28 ~ 08/01 | 4차 업데이트 : (디스콰이엇에 서비스 v4 업데이트 홍보)
<br>

## 아키텍처 구조
> [인프라 아키텍처 v1](https://drive.google.com/file/d/1SXzzXrDeQIwihlRfmJkigSHT2YcapG-9/view?usp=drive_link)
<br>

## ERD
- [ERD Cloud](https://www.erdcloud.com/d/xzGYc82WudG49PnQb)
- [테이블 정의서 및 설계 근거, 향후 확장성](https://github.com/100-hours-a-week/15-Leafresh-wiki/wiki/Backend:-ERD-%EC%84%A4%EA%B3%84)
<br>

## API
- [Google Sheet](https://docs.google.com/spreadsheets/d/1fjbgLy26XgWpwD8rlYY179Z9ogdjVgC2CzIwbFQ2C8g/edit?gid=1123836525#gid=1123836525)
- [Best Practice 문서](https://github.com/100-hours-a-week/15-Leafresh-wiki/wiki/Backend:-API-%EC%84%A4%EA%B3%84)
<br>

## Link
- [Meeting Log](https://github.com/100-hours-a-week/15-Leafresh-wiki/wiki/Meeting-Log)
- [Link Info](https://github.com/100-hours-a-week/15-Leafresh-wiki/wiki/Link-Info)
- [Gallery](https://github.com/100-hours-a-week/15-Leafresh-wiki/wiki/Gallery)

<br>

## 하위 위키 보기
- [Frontend Wiki](https://github.com/100-hours-a-week/15-Leafresh-wiki/wiki/Frontend-Wiki)
- [Backend Wiki](https://github.com/100-hours-a-week/15-Leafresh-wiki/wiki/Backend-Wiki)
- [AI Wiki](https://github.com/100-hours-a-week/15-Leafresh-wiki/wiki/AI-Wiki)
- [Cloud Wiki](https://github.com/100-hours-a-week/15-Leafresh-wiki/wiki/Cloud-Wiki)


<br> 

## 트러블슈팅 로그
- [Frontend Troubleshooting](https://github.com/100-hours-a-week/15-Leafresh-wiki/wiki/Frontend-Troubleshooting)
- [Backend Troubleshooting](https://github.com/100-hours-a-week/15-Leafresh-wiki/wiki/Backend-Troubleshooting)
- [AI Troubleshooting](https://github.com/100-hours-a-week/15-Leafresh-wiki/wiki/AI-Troubleshooting)
- [Cloud Troubleshooting](https://github.com/100-hours-a-week/15-Leafresh-wiki/wiki/Cloud-Troubleshooting)



