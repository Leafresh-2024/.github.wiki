# DNS

## 1. 포트포워딩

* 먼저 터미널 / CMD 을 킨후

-윈도우-
```
$ ipconfig
```

-MacOS-
```
$ ifconfig
```

* 를 입력하여 본인의 ip를 찾는다

<img width="600" alt="ipconfig" src="https://github.com/user-attachments/assets/334023d2-2f84-4a92-9d5e-6719fce74101">
<br><br>

* 웹 브라우저에 기본 게이트웨이 ip 주소를 입력하면 공유기 설정으로 들어갈 수 있다.

    - 아이피타임 기준 / 고급설정 -> NAT/라우터 관리 -> 포트포워드 설정

<img width="600" alt="포트포워딩" src="https://github.com/user-attachments/assets/961d5617-6535-4f6b-9154-c4062e25a824">

    - Docker에 배포중인 컨테이너의 포트번호와, SSL 인증을 위한 80, 443 포트를 열어준다.

## 2. Domain Name 구매

