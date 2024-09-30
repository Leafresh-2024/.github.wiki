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

* 가비아 접속 / [가비아 링크](https://www.gabia.com/)

<img width="600" alt="가비아1" src="https://github.com/user-attachments/assets/525eebf3-fa60-4d21-a419-ca9521c6d514">

    - 가비아에 www.leafresh.shop 을 검색하여 구매

## 3. 네임서버 이관

### 1. 클라우드플레어에 도메인 추가하기

* 클라우드플레어 가입 및 로그인
    * [Cloudflare 홈페이지](https://www.cloudflare.com/)에 접속하여 계정을 생성하거나 로그인합니다.

* 도메인 추가
    * 로그인 후 대시보드에서 "사이트 추가(Add a Site)" 버튼을 클릭합니다.
    * 이전하려는 도메인 이름을 입력하고 "추가(Add)"를 클릭합니다.

<img width="600" alt="클라우드플레어1" src="https://github.com/user-attachments/assets/00a2682e-4b81-4e69-af28-9adaaa7dfc24">
<br>
<img width="600" alt="클라우드플레어2" src="https://github.com/user-attachments/assets/90595e0c-2a91-47b2-8cf8-c82299e6d64a">
<br>

* 플랜 선택
    * 무료 플랜을 포함하여 원하는 플랜을 선택하고 "확인(Confirm)"을 클릭합니다.

* DNS 레코드 확인

    * 클라우드플레어가 자동으로 도메인의 DNS 레코드를 스캔합니다.
    * 스캔 결과를 확인하고 필요한 경우 레코드를 수정하거나 추가합니다.
    * "계속하기(Continue)"를 클릭합니다.

### 2. 클라우드플레어 네임서버 정보 확인
* 클라우드플레어는 도메인에 할당된 네임서버 두 개를 제공합니다.

```
// 예시
galilea.ns.cloudflare.com
micah.ns.cloudflare.com
```

* 이 네임서버 주소를 메모해 둡니다.

### 3. 가비아에서 네임서버 변경하기
* 가비아 로그인
    * [가비아 홈페이지](https://www.gabia.com/)에 접속하여 계정에 로그인합니다.

* 도메인 관리로 이동
    * 상단 메뉴에서 "도메인 관리"를 선택합니다.
    * 목록에서 이전하려는 도메인을 선택합니다.

<img width="600" alt="가비아이관1" src="https://github.com/user-attachments/assets/255a1c28-25d1-4b40-b670-0762e2601b48">
<br>

* 네임서버 변경
    * 도메인 상세 페이지에서 "네임서버 관리" 또는 "네임서버 변경" 옵션을 찾습니다.
    * 현재 설정된 네임서버를 클라우드플레어에서 제공한 네임서버로 변경합니다.
        * 네임서버 1: galilea.ns.cloudflare.com
        * 네임서버 2: micah.ns.cloudflare.com
    * 변경 사항을 저장하고 확인합니다.

<img width="600" alt="가비아이관2" src="https://github.com/user-attachments/assets/379f9181-67c6-4e2f-a26b-6b8f8342ca4c">
<br>

### 4. 변경 사항 전파 대기
* 네임서버 변경이 전 세계적으로 전파되기까지 최대 24~48시간이 소요될 수 있습니다.
* 클라우드플레어 대시보드에서 상태를 모니터링할 수 있습니다.
    * 네임서버 변경이 완료되면 클라우드플레어에서 확인 메시지가 표시됩니다.

### 5. 클라우드플레어 설정 완료
* 네임서버 변경 후, 클라우드플레어에서 추가 설정을 진행할 수 있습니다.
    * SSL/TLS 설정: 사이트의 보안을 위해 SSL 인증서를 설정합니다.
    * 방화벽 규칙: 트래픽을 제어하기 위한 방화벽 설정을 구성합니다.
    * 속도 최적화: 캐싱 및 기타 성능 향상 기능을 활용합니다.
