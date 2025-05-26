# Java 버전 불일치로 인한 Spring Boot 실행 실패

## 문제 요약
Scouter 설치 이후 백엔드 서버를 수동으로 실행하려고 했으나, Java 버전 불일치로 인해 실행에 실패함.

## 문제 상황

서버에서 Spring Boot JAR 실행 시, 아래와 같은 오류가 발생: 

```bash
Exception in thread "main" java.lang.UnsupportedClassVersionError:
backend.Application has been compiled by a more recent version of the Java Runtime (class file version 61.0),
this version of the Java Runtime only recognizes class file versions up to 52.0
```

→ JAR 파일이 Java 17+ 로 컴파일되었지만, 실행 환경이 Java 8이어서 실행 불가

## 원인 분석 

### Scouter 설치로 인한 Java 기본 버전이 변경됨

- Scouter APM은 Java 8 기반에서만 정상 작동함 
- 따라서 Scouter 설치 시 **서버의 기본 Java 버전이 Java 8로 설정됨**
- 백엔드는 Java 21로 빌드되어 있어, `jar -jar` 실행시 충돌 발생 

현재 설치된 Java 목록 확인:

```bash
$ sudo update-alternatives --list java
/usr/lib/jvm/java-21-openjdk-amd64/bin/java
/usr/lib/jvm/zulu-21-amd64/bin/java
/usr/lib/jvm/java-8-openjdk-amd64/jre/bin/java ← 현재 기본값
```

## 해결 방법

### Java 21 경로 직접 명시하여 실행

기존 실행 방식 (오류 발생):
```
nohup env $(grep -v '^#' .env.bigbang-prod | xargs) java -jar backend-0.0.1-SNAPSHOT.jar > backend.log 2>&1 & 
```

</br>

수정된 실행 명령어 (java 명령어 대신, Java 21의 실제 경로를 직접 지정함):
```
nohup env $(grep -v '^#' .env.bigbang-prod | xargs) /usr/lib/jvm/java-21-openjdk-amd64/bin/java -jar backend-0.0.1-SNAPSHOT.jar > backend.log 2>&1 &
```


