## 🌿 목차
> 1. [전체 시스템 아키텍처](#1-전체-시스템-아키텍처)
> 2. [사용 기술 명세](#2-사용-기술-명세)
> 3. [모니터링 설계](#3-모니터링-설계)
> 4. [부하 테스트 결과 (시뮬레이션)](#4-부하-테스트-결과)
> 5. [인프라 설계의 효과](#5-인프라-설계의-효과)

<br>
<br>

## 1. 전체 시스템 아키텍처

1.1. 전체 AI 아키텍처

<img width="850" alt="image" src="https://github.com/user-attachments/assets/7cdd35c4-f8e1-4f66-b969-21fe897bd2a3" />


1.2. 이미지 모델 세부 아키텍처

<img width="850" alt="image" src="https://github.com/user-attachments/assets/af5d7d1b-03b8-47d7-95c4-62f9c0c3fbac" />

 - BE -> Load Balancer : 인증 요청 (POST) <br>
 - Load Balancer -> FastAPI (AI) server : 요청 분산 <br>
 - FastAPI가 요청 내용을 json.dumps()로 문자열 반환 : JSON -> String <br>
 - SQS에 JSON 문자열 저장 <br>
 - Worker가 Long Polling으로 SQS를 계속 모니터링 (max 20s) <br>
 - Message가 존재할 경우 가져옴 <br>
 - json.loads()로 복원 : String -> JSON <br>
 - S3에서 URL로 원본 이미지 파일 찾아서 다운로드 <br>
 - challengeName + image file을 vLLM 모델에 입력 <br>
 - AI (FastAPI) -> BE : 결과 전송 (POST)


1.3. 텍스트 모델 세부 아키텍처


<br>

## 2. 사용 기술 명세


<br>

## 3. 모니터링 설계


<br>

## 4. 부하 테스트 결과


<br>

## 5. 인프라 설계의 효과


<br>

