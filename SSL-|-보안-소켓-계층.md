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

    - SSL/TLS 개요에서 암호화 Level을 전체(엄격)으로 설정



