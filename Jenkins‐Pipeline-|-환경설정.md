# Jenkins‐Pipeline | 환경설정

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
docker run -d -p 8080:8080 -p 50000:50000 --name jenkins-leafresh -v jenkins_home:/var/jenkins_home jenkins/jenkins:lts
```
<br>

## 3. 실행이 완료되면 Jenkins에 접속하여 초기 세팅을 완료한다.

### 1. 먼저 실행되어 있는 Jenkins의 컨테이너 로그를 열어 비밀번호를 확인한다.
```bash
docker logs [ Container-Id ]
```

<img width="600" alt="스크린샷 2024-09-30 오전 10 04 05" src="https://github.com/user-attachments/assets/ec10bc5a-3ace-43f0-8364-7dc0eaa75af8">
<br>

### 2. localhost:8080 접속후 로그에서 확인한 비밀번호를 입력

<img width="600" alt="스크린샷 2024-09-30 오전 10 05 00" src="https://github.com/user-attachments/assets/67671777-5111-4fcb-a129-886d70fa1bc1">
<br>

### 3. 추천플러그인으로 설치

<img width="600" alt="스크린샷 2024-09-30 오전 10 05 18" src="https://github.com/user-attachments/assets/5013268d-5954-4a85-95e6-6cdd563fa4fe">
<br>

### 4. Admin계정을 생성
<img width="600" alt="스크린샷 2024-09-30 오전 10 13 38" src="https://github.com/user-attachments/assets/0a6ef0e9-1a55-48bf-a30d-d13ae077477d">
<br>

### 5. 인스턴스 구성은 기본값으로
<img width="600" alt="스크린샷 2024-09-30 오전 10 15 03" src="https://github.com/user-attachments/assets/9eab0e4a-6067-4455-9c06-79f709844b55">
<br>

### 6. 세팅완료!
<img width="600" alt="스크린샷 2024-09-30 오전 10 15 32" src="https://github.com/user-attachments/assets/cff68b54-5158-46b0-88cd-78a67ef28172">
<br>

## 4. Pipeline을 구성하기 전에 Plugins, Tools, Credentials 세팅

### 1. Docker Plugins 세팅

<img width="600" alt="스크린샷 2024-09-30 오전 10 19 08" src="https://github.com/user-attachments/assets/315325c3-bf91-4a64-bdcc-9fdc436661a0">

* Available plugins | 1번

* Docker 검색

* Install에 체크 | 2번

* Install 버튼클릭 | 3번 
<br><br>

### 2. Tools 세팅

* Gradle 설정
<img width="600" alt="스크린샷 2024-09-30 오전 10 30 16" src="https://github.com/user-attachments/assets/6c87797f-9a14-4df6-9c5b-b3210be47cf8">
<br><br>

* Docker 설정
<img width="600" alt="스크린샷 2024-09-30 오전 10 37 05" src="https://github.com/user-attachments/assets/33a62b01-dfc1-49fe-a5f0-ec18077133e7">
<br><br>

### 3. Credentials 세팅

* Domains의 (global)클릭
<img width="600" alt="스크린샷 2024-09-30 오전 10 38 58" src="https://github.com/user-attachments/assets/2a0f90fa-8fb2-4003-864d-08e2660d24d2">
<br><br>

* Add Credentials 클릭
<img width="600" alt="스크린샷 2024-09-30 오전 10 41 20" src="https://github.com/user-attachments/assets/66d83bfc-7284-48c8-8cce-cc2986a9be60">
<br><br>

* Docker Hub Push를 위한 Docker계정 입력
<img width="600" alt="스크린샷 2024-09-30 오전 10 42 46" src="https://github.com/user-attachments/assets/0aa0cc98-ba06-4707-bfb5-30b931f36cf0">
<br><br>

* Github Clone & Webhooks를 위한 SSH Key 등록
<img width="600" alt="스크린샷 2024-09-30 오전 10 45 20" src="https://github.com/user-attachments/assets/673ad47d-9638-41b9-99a2-3b8c3ad04b68">
<br><br>

<img width="600" alt="스크린샷 2024-09-30 오전 10 47 43" src="https://github.com/user-attachments/assets/b38c016d-218d-400e-a798-8ab6d2b514a6">
<br><br>

* Spring Backend 실행을 위한 Yml 파일 등록
<img width="600" alt="스크린샷 2024-09-30 오전 10 49 39" src="https://github.com/user-attachments/assets/628992fb-42d0-4772-96c3-8b34b2ccf8a2">
<br><br>

* Credentials 세팅완료!
<img width="600" alt="스크린샷 2024-09-30 오전 10 49 46" src="https://github.com/user-attachments/assets/794302fa-1098-4a58-8d8e-21860d14dc5e">
<br><br>

---

+ 작성자 : 주순태