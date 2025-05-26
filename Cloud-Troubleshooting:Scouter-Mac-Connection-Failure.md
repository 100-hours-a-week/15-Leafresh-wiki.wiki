# Scouter Client (Mac)에서 GCP Collector 연결 실패 이슈

## 문제 요약

Mac에서 Scouter Client를 사용해 GCP VM에 설치된 Scouter Collector로 접속을 시도했으나, 연결이 되지 않으며 포트 타임아웃 현상이 발생함. Collector는 GCP VM에서 정상적으로 실행 중인 상태임에도 불구하고 외부에서 접근이 불가능한 상황임.

## 문제 상황
현재까지 추정되는 원인은 다음과 같음:
- GCP VM 내부에서는 Scouter Collector가 포트 6100에서 정상적으로 실행되고 있음.
- Mac에서 Scouter Client 실행 후 Collector IP 입력 시 연결 실패
- `nc -vz <external-ip> 6100` 커맨드로 테스트해도 Operation timed out 발생
- GCP 콘솔에서 로그 확인 시 Collector 실행은 정상이며, 내부 포트 바인딩도 문제 없음
- Logs Explorer 버튼 클릭 시 GCP 기본 페이지로만 이동되고, Scouter 클라이언트 화면에는 Collector 정보가 뜨지 않음

## 해결방법 (시도중)
- GCP VM에 적용된 방화벽 규칙에서 포트 6100 인바운드 허용 확인 및 적용
- `scouter.conf` 파일에서 `net_collector_ip=0.0.0.0` 으로 수정 후 Collector 재시작