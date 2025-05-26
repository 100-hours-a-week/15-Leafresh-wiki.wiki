# 백엔드 서버 구동 중 DB 연동 오류

## 문제 요약

- Spring Boot 기반 백엔드 서버 실행시, MySQL DB와의 연동 오류로 인해 애플리케이션이 정상적으로 구동되지 않음.
- 사용자 인증, 포트 연결, DB 존재 여부 등 여러 문제들이 연쇄적으로 발생하면서 서버 구동 실패 

## 문제 상황

서버 실행시 Hibernate 초기화 과정에서 다음과 같은 오류가 발생하며 종료되었음:
- Access denied for user 'root'@'localhost'
- Communications link failure
- Unknown database 'leafresh'
- mysql.service: Failed with result 'exit-code'
- InnoDB: Unable to lock ./ibdata1
이로 인해 Hibernate의 EntityManagerFactory 초기화가 실패하고, Spring Boot의 ApplicationContext 로딩이 중단됨.

## 원인 분석

- 우선 MySQL의 `root` 계정으로의 접근이 거부되었는데, 이는 비밀번호 설정 시 문법 오류가 있었거나 `validate_password.policy`를 충족하지 못한 것이 원인이었음
- 이후 연결 시도에서는 `Communications link failure`가 발생했는데, 이는 MySQL 서버가 제대로 실행되지 않거나 포트 충돌이 발생했을 때 나오는 전형적인 오류였음. </br> 실제로 `mysqld_safe``mysqld`가 동시 실행 중이었고, 이로 인해 락 파일 충돌 문제가 발생하고 있었음. 
- 마지막으로 `Hibernate`가 참조하는 leafresh 데이터베이스가 MySQL에는 존재하지 않아, 해당 DB를 찾지 못하는 오류도 반복적으로 발생함. 

## 해결 방법 

- 먼저 비밀번호 정책 오류를 해결하기 위해, 대소문자·숫자·특수문자를 포함한 복잡한 비밀번호를 사용해 `ALTER USER` 문법을 수정했고, 그 결과 root 계정으로 정상 로그인할 수 있었음.
- 다음으로 `mysql.service`가 계속 실패하는 이유를 찾기 위해 journalctl 로그를 확인했고, Unable to lock ./ibdata1 에러가 발생하고 있음을 확인함. </br> 이는 mysqld_safe가 백그라운드에서 실행 중이라 락 파일이 점유된 상황이었고, `ps aux`와 `kill` 명령어로 중복된 프로세스를 종료한 뒤 문제를 해결함.
- 그 후 .env 설정값을 다시 확인하고, Hibernate에서 참조하는 leafresh 데이터베이스가 존재하지 않다는 문제를 해결하기 위해 MySQL에 직접 접속해 `CREATE DATABASE leafresh` 명령어로 DB를 생성함.
- 마지막으로 백엔드 서버를 재실행한 결과, Hibernate가 정상적으로 데이터베이스와 연결되었고 Spring Boot 애플리케이션도 성공적으로 구동되었음.