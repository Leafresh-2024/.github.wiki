# SSL
> SSL 인증서를 설치하는 이유는 웹 사이트와 사용자의 브라우저 간에 전송되는 데이터를 안전하게 보호하기 위해서입니다. <br>
> SSL(Secure Sockets Layer) 인증서는 데이터 암호화를 통해 중간에서 데이터가 도청되거나 변조되는 것을 방지합니다. <br>
> 이를 통해 웹 사이트의 신뢰성을 높이고 사용자에게 안전한 환경을 제공합니다. <br>

## 1. 클라우드 플레어 DNS 레코드 설정

<img width="600" alt="DNS 레코드 설정" src="https://github.com/user-attachments/assets/e815a597-4120-4ec6-a528-39903025574f">
<br>

    - A타입의 레코드를 만들어준다

        - 유형 : A | 이름 : leafresh.shop | IPv4 주소 : [ 공인 IP ] | 프록시: true | 와일드카드

        - 유형 : A | 이름 : www | IPv4 주소 : [ 공인 IP ] | 프록시: true | www 도메인

        - 유형 : A | 이름 : api| IPv4 주소 : [ 공인 IP ] | 프록시: true | api 도메인

        - 유형 : A | 이름 : jenkins | IPv4 주소 : [ 공인 IP ] | 프록시: true | jenkins 도메인

## 2. 원본서버

<img width="600" alt="SSL 개요" src="https://github.com/user-attachments/assets/53283b3e-1b5c-4c3d-baa7-cc9362bf2a69">

    - SSL/TLS 개요에서 암호화 Level을 전체(엄격)으로 설정한다.

<img width="600" alt="SSL 개요" src="https://github.com/user-attachments/assets/96bbe1ba-3a3f-4e0f-ae32-3492faf5a09e">

    - 에지인증서 탭의 SSL 인증서가 발급이 되어있는걸 확인한다.

    - 항상 HTTPS 사용-> 사용

    - TLS 1.3 -> 사용

    - 자동 HTTPS 다시 쓰기 -> 사용

<img width="600" alt="SSL 개요" src="https://github.com/user-attachments/assets/52eb9697-f420-41ed-a30e-a69c6d74b90c">

    - 원본 서버의 인증서 생성을 누른후 위에 레코드설정 해놓은 도메인을 입력

<img width="600" alt="SSL 개요" src="https://github.com/user-attachments/assets/96f64b6e-bf38-48b9-801a-8b5e18ac0527">

    - 유효기간은 15년 (Default)로 둔다.

    - 저장후 나오는 원본 인증서와 개인키를 저장.

## 3. NGINX 설정
> SSL인증서를 설치하는 방법은 다양하게 있는데 본 프로젝트에서 사용한 방식인 NGINX로 설정하는 방법을 설명하겠다.

### 1. Ubuntu 설치

* [Microsoft Store 링크](https://apps.microsoft.com/detail/9pdxgncfsczv?rtc=1&hl=ko-kr&gl=KR)

    - 윈도우 환경에서 NGINX를 사용하기 위해 Unbuntu를 설치해 준다.

    - 첫 실행 시, 사용자 이름과 비밀번호를 설정하라는 메시지가 나타납니다. 

    - 원하는 사용자 이름과 비밀번호를 입력합니다. (비밀번호 입력 시 화면에 표시되지 않으니 주의하세요)

    - ubuntu 환경에서 붙여넣기는 마우스 우클릭이다!

### 2. NGINX 설치

1. 패키지 목록 업데이트

```bash
sudo apt update
```

2. NGINX 설치

```bash
// -y 옵션 때문에 자동으로 yes 선택
sudo apt install nginx -y
```

3. Nginx 서비스 시작 및 확인

```bash
// 서비스 시작
sudo service nginx start
```

```bash
// 서비스 상태 확인
sudo service nginx status
```

<img width="600" alt="NGINX 설치" src="https://github.com/user-attachments/assets/f4e7708d-4125-492c-bcaa-9fd72df3bf3f">

    - 정상적으로 설치되어 실행되고 있는 모습

### 3. SSL 인증서 설치

1. 인증서 파일 저장
> 먼저 원본서버에서 받아놓은 SSL 인증서 파일을 origin.pem (SSL 인증서 파일), <br>
> 개인 키파일을 origin-key.pem (SSL 키 파일) 로 저장한다.

2. 인증서 파일을 Ubuntu로 옮기기

> 먼저 인증서파일을 저장하기 위한 경로를 생성
```bash
sudo mkdir -p /etc/nginx/ssl
````
<br>

3. 다운받은(저장한) 인증서파일이 Downloads 폴더에 존재한다면, 아래의 명령어로 저장한다.
```bash
cp /mnt/c/Users/<사용자명>/Downloads/origin.pem /etc/nginx/ssl
cp /mnt/c/Users/<사용자명>/Downloads/origin-key.pem /etc/nginx/ssl
```
<br>

4. 복사한 파일들의 권한을 부여한다
```bash
sudo chmod 600 /etc/nginx/ssl/origin-key.pem
sudo chmod 644 /etc/nginx/ssl/origin.pem
```

5. Nginx에 SSL 설정 추가하기
```bash
// vi, nano 편집기를 이용하여 편집한다.
sudo nano /etc/nginx/sites-available/default
```

```bash
server {
        listen 80;
        server_name leafresh.shop www.leafresh.shop;

        # 모든 HTTP 트래픽을 HTTPS로 리디렉션
        return 301 https://$host$request_uri;
}

server {
        listen 443 ssl;
        server_name leafresh.shop www.leafresh.shop;

        ssl_certificate /home/leafresh/cloudflare_ssl/origin.pem;
        ssl_certificate_key /home/leafresh/cloudflare_ssl/origin.key;

        ssl_protocols TLSv1.2 TLSv1.3;
        ssl_ciphers HIGH:!aNULL:!MD5;

        root /var/www/html;
        index index.html index.htm;

        location / {
                try_files $uri $uri/ =404;
        }
}

# api.leafresh.shop HTTP 서버 블록
server {
        listen 80;
        server_name api.leafresh.shop;

        # 모든 HTTP 트래픽을 HTTPS로 리디렉션
        return 301 https://$host$request_uri;
}

# api.leafresh.shop HTTPS 서버 블록
server {
        listen 443 ssl;

        server_name api.leafresh.shop;

        ssl_certificate /home/leafresh/cloudflare_ssl/origin.pem;
        ssl_certificate_key /home/leafresh/cloudflare_ssl/origin.key;

        ssl_protocols TLSv1.2 TLSv1.3;
        ssl_ciphers HIGH:!aNULL:!MD5;

        # 프록시 설정
        location / {
                proxy_pass http://localhost:8081;
                proxy_set_header Host $host;
                proxy_set_header X-Real-IP $remote_addr;
                proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
                proxy_set_header X-Forwarded-Proto $scheme;


                # 추가적인 프록시 설정 (옵션)
                proxy_http_version 1.1;
                proxy_set_header Connection "";
                proxy_buffering off;
        }

         location /ws { # WebSocket 요청 경로
                 proxy_pass http://localhost:8081; # Spring 서버 주소
                 proxy_http_version 1.1;
                 proxy_set_header Upgrade $http_upgrade;
                 proxy_set_header Connection "upgrade";
                 proxy_set_header Host $host;
                 proxy_set_header X-Real-IP $remote_addr;
                 proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
                 proxy_set_header X-Forwarded-Proto $scheme;
         }
}

# jenkins.leafresh.shop HTTP 서버 블록
server {
        listen 80;
        server_name jenkins.leafresh.shop;

        # 모든 HTTP 트래픽을 HTTPS로 리디렉션
        return 301 https://$host$request_uri;
}

# jenkins.leafresh.shop HTTPS 서버 블록
server {
        listen 443 ssl;
        server_name jenkins.leafresh.shop;

        ssl_certificate /home/leafresh/cloudflare_ssl/origin.pem;
        ssl_certificate_key /home/leafresh/cloudflare_ssl/origin.key;

        ssl_protocols TLSv1.2 TLSv1.3;
        ssl_ciphers HIGH:!aNULL:!MD5;

        location / {
                proxy_pass http://localhost:8080;
                proxy_set_header Host $host;
                proxy_set_header X-Real-IP $remote_addr;
                proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
                proxy_set_header X-Forwarded-Proto $scheme;


                # 추가적인 프록시 설정 (옵션)
                proxy_http_version 1.1;
                proxy_set_header Connection "";
                proxy_buffering off;
        }
}
```

6. Nginx 설정 테스트 및 재시작
```bash
sudo nginx -t

// nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
// nginx: configuration file /etc/nginx/nginx.conf test is successful
// 문제가 없다면 위와 같은 문구 출력
```

7. Nginx 재시작
```bash
sudo service nginx restart
```

### 4. 방화벽 허용

1. UFW 방화벽의 상태확인
```bash
sudo ufw status
```

2. Nginx를 위한 방화벽 규칙 열기
```bash
// NGINX 프로필확인하기
sudo ufw app list
```

```bash
Available applications:
  Nginx Full
  Nginx HTTP
  Nginx HTTPS
  OpenSSH
```

```bash
// HTTP와 HTTPS를 허용하기 위한 명령어
sudo ufw allow 'Nginx Full'
```

3. 방화벽 설정 적용 확인
```bash
sudo ufw status
```
> Nginx Full, Nginx HTTP, 또는 Nginx HTTPS가 "ALLOW"로 표시되면 성공적으로 설정된 것이다.

### 5. SSL 인증서 설치 완료

> 이제 NGINX를 이용한 인증서 설치는 완료되었고 HTTPS://<도메인> 에 접속하여 문제없이 접속이 되는지 확인한다.

---

+ 작성자 : 주순태