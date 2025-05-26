# Scouter Client (Mac)에서 GCP VM의 Collector 서버 연결 실패

## 문제 요약

Mac에서 Scouter Client를 사용해 GCP VM에 설치된 Scouter Collector로 접속을 시도했으나, 연결이 되지 않으며 포트 타임아웃 현상이 발생함. Collector는 GCP VM에서 정상적으로 실행 중인 상태임에도 불구하고 외부에서 접근이 불가능한 상황임.

## 문제 상황

- Scouter Collector가 정상 실행 중이고 6100 포트를 사용함에도 불구하고 Mac에서 telnet <외부IP> 6100 명령어 실행 시 다음과 같은 에러 발생:
```bash
telnet: connect to address 35.216.67.147: Operation timed out
telnet: Unable to connect to remote host
```
- Scouter UI 애플리케이션에서 <외부IP>:6100 입력 시 연결 실패

## 원인 분석
- GCP Firewall Rule 설정 시 Network 항목을 기본값인 `default`로 잘못 설정함
- 실제 인스턴스가 속한 VPC는 `leafresh`였기 때문에 방화벽 규칙이 해당 VM에 적용되지 않음
- `netstat` 명령어로 확인한 결과, Collector는 정상적으로 6100 포트에서 Listen 중이었음
```bash
tcp6 :::6100 :::* LISTEN 70951/java
```
- 또한 `ufw` 상태에서도 `6100/tcp`가 허용되지 않은 상태였음

## 해결방법

### 1. GCP 방화벽 규칙 수정 
- 기존에 잘못 설정된 default 네트워크의 규칙 대신 `leafresh` 네트워크에 대해 TCP 6100 포트를 허용하는 새로운 규칙 생성
- 적용 대상은 `0.0.0.0/0`, `ingress` 방향

### 2. VM 내부 UFW 설정 추가
```bash
sudo ufw allow 6100
```

### 3. 접속 테스트 (Mac)
```bash
telnet 35.216.67.147 6100
```

- 성공시:
```bash
Connected to 147.67.216.35.bc.googleusercontent.com.
Escape character is '^]'.
Connection closed by foreign host.
```
### 4. Scouter Client UI 설정 
- Collector Host에 <외부IP>:6100 입력 후 정상적으로 로그 수신됨