# Jenkins Pipeline 구성방법

## 1. 먼저 도커데스크탑을 로컬에 인스톨한다  

- 운영체제와 아키텍처를 본인의 환경에 맞게 적용하여 인스톨한다.
- [Docker Desktop 설치링크](https://www.docker.com/products/docker-desktop/)
<br>

## 2. Docker의 설치가 완료되었다면, Jenkins컨테이너를 Docker에 실행한다.

- 최신버전의 Jenkins 이미지를 Pull받는다.
```bash
docker pull jenkins/jenkins:lts
```
<br>

- 그다음 받은 이미지를 실행시킨다.  **이때 Jenkins는 localhost:8080포트로 실행된다.**
```bash
docker run -d -p 8080:8080 -p 50000:50000 --name myjenkins -v jenkins_home:/var/jenkins_home jenkins/jenkins:lts
```
<br>

## 3. 실행이 완료되면 Jenkins에 접속하여 초기 세팅을 완료한다.

### 1. 먼저 실행되어 있는 Jenkins의 컨테이너 로그를 열어 비밀번호를 확인한다.
```bash
docker logs [ Container-Id ]
```

<img width="450" alt="스크린샷 2024-09-30 오전 10 04 05" src="https://github.com/user-attachments/assets/ec10bc5a-3ace-43f0-8364-7dc0eaa75af8">
<br>

### 2. localhost:8080 접속후 로그에서 확인한 비밀번호를 입력

<img width="450" alt="스크린샷 2024-09-30 오전 10 05 00" src="https://github.com/user-attachments/assets/67671777-5111-4fcb-a129-886d70fa1bc1">
<br>

### 3. 추천플러그인으로 설치

<img width="450" alt="스크린샷 2024-09-30 오전 10 05 18" src="https://github.com/user-attachments/assets/5013268d-5954-4a85-95e6-6cdd563fa4fe">
<br>

### 4. Admin계정을 생성
<img width="450" alt="스크린샷 2024-09-30 오전 10 13 38" src="https://github.com/user-attachments/assets/0a6ef0e9-1a55-48bf-a30d-d13ae077477d">
<br>

### 5. 인스턴스 구성은 기본값으로
<img width="450" alt="스크린샷 2024-09-30 오전 10 15 03" src="https://github.com/user-attachments/assets/9eab0e4a-6067-4455-9c06-79f709844b55">
<br>

### 6. 세팅완료!
<img width="450" alt="스크린샷 2024-09-30 오전 10 15 32" src="https://github.com/user-attachments/assets/cff68b54-5158-46b0-88cd-78a67ef28172">
<br>
