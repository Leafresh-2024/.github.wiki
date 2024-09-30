# Jenkins Pipeline 구성방법

### 1. 먼저 도커데스크탑을 로컬에 인스톨한다

- 운영체제와 아키텍처를 본인의 환경에 맞게 적용하여 인스톨한다.
- [Docker Desktop 설치링크](https://www.docker.com/products/docker-desktop/)

### 2. Docker의 설치가 완료되었다면, Jenkins컨테이너를 Docker에 실행한다.

- 최신버전의 Jenkins 이미지를 Pull받는다.
```bash
docker pull jenkins/jenkins:lts
```

- 그다음 받은 이미지를 실행시킨다.  **이때 Jenkins는 localhost:8080포트로 실행된다.**
```bash
docker run -d -p 8080:8080 -p 50000:50000 --name myjenkins -v jenkins_home:/var/jenkins_home jenkins/jenkins:lts
```

### 3. 실행이 완료되면 http://localhost:8080으로 접속하여 초기 세팅을 완료한다.

