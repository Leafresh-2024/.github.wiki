# Jenkins‐Pipeline | Pipeline Script

## 1. Pipeline 생성

* 새로운 Item 클릭
<img width="600" alt="스크린샷 2024-09-30 오전 11 20 37" src="https://github.com/user-attachments/assets/f4ccf491-4be0-4012-b756-b2c72f1edbf4">
<br><br>

* 프로젝트명을 입력하고 Pipeline으로 생성
<img width="600" alt="스크린샷 2024-09-30 오전 11 29 03" src="https://github.com/user-attachments/assets/9c9bda2d-bc32-41d2-8edc-effe81e3d5d6">
<br><br>

* 파이프라인 설정
<img width="600" alt="스크린샷 2024-09-30 오전 11 31 45" src="https://github.com/user-attachments/assets/ebe82d53-b864-4ac7-ac00-bb947f5891e9">

    - Do not allow concurrent builds 체크

    - Abort previous builds 체크

    - Do not allow the pipeline to resume if the controller restarts

    - GitHub project

        - Project url / Github repository SSH Clone의 주소를입력

    - Pipeline speed/durability override 체크

        - Custom Pipeline Speed/Durability Level / Performance 로 설정

<img width="600" alt="스크린샷 2024-09-30 오전 11 38 52" src="https://github.com/user-attachments/assets/6519f0ef-c4e8-4d4d-967d-a54b3e99bcc5">

    - Preserve stashes from completed builds 체크

        - Keep this many of the most recent builds' stashes / 2 로 설정

    - Throttle builds

        - Number of builds / 3 으로 설정
     
        - Time period / Second (Default)

    - 오래된 빌드 삭제

        - Strategy / Log Rotation (Deafault)

            - 빌드 이력 유지 기간(일) / 14 로 설정

            - 보관할 최대갯수 / 7 로 설정

<img width="600" alt="스크린샷 2024-09-30 오전 11 39 10" src="https://github.com/user-attachments/assets/acf4d62b-cc44-46be-aecd-e49da285b984">

                - 산출물 보관 일수 / 14 로 설정

                - Max # of builds to keep with artifacts / 7 로 설정

    - GitHub hook trigger for GITScm polling 체크
