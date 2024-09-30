# Jenkins‐Pipeline | Pipeline Script

## 1. Pipeline 생성

* 새로운 Item 클릭
<img width="600" alt="스크린샷 2024-09-30 오전 11 20 37" src="https://github.com/user-attachments/assets/f4ccf491-4be0-4012-b756-b2c72f1edbf4">
<br><br>

* 프로젝트명을 입력하고 Pipeline으로 생성
<img width="600" alt="스크린샷 2024-09-30 오전 11 29 03" src="https://github.com/user-attachments/assets/9c9bda2d-bc32-41d2-8edc-effe81e3d5d6">
<br><br>

## 2. 파이프라인 설정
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

## 3. Pipeline 스크립트 작성

<img width="600" alt="스크린샷 2024-09-30 오전 11 48 05" src="https://github.com/user-attachments/assets/49fbaed9-1b64-4404-a5c7-5d526b5953ad">

```
pipeline {
    agent any  // 모든 가용한 에이전트에서 파이프라인을 실행

    tools {
        gradle "gradle"  // "gradle"이라는 이름의 Gradle 도구 사용
        dockerTool "Gdocker"  // "Gdocker"라는 이름의 Docker 도구 사용
    }

    environment {
        // 파이프라인 전반에서 사용할 환경 변수 정의
        GIT_PROJECT = "leafresh_app"
        DOCKER_IMAGE_NAME = 'stjoo0925/leafresh2024'
        DOCKER_CREDENTIALS_ID = "leafresh-docker"
        DOCKER_CONTAINER_NAME = "leafresh_app"
        HOST_PORT = "8081"  // 호스트에서 사용할 포트
        CONTAINER_PORT = "8080"  // 컨테이너 내부에서 사용할 포트
    }

    stages {
        stage('Prepare Environment') {
            steps {
                sh '''
                // .ssh 디렉토리가 없으면 생성하고, GitHub를 known_hosts에 추가
                if [ ! -d ~/.ssh ]; then
                    mkdir -p ~/.ssh
                    ssh-keyscan github.com >> ~/.ssh/known_hosts
                fi
                '''
            }
        }

        stage('Clone Repository') {
            steps {
                dir("$GIT_PROJECT") {  // 프로젝트 디렉토리로 이동
                    checkout([
                        $class: 'GitSCM',
                        branches: [[name: '*/dev']],  // 'dev' 브랜치 체크아웃
                        userRemoteConfigs: [[
                            credentialsId: 'leafresh-git',  // Git 접근을 위한 크리덴셜 ID
                            url: 'git@github.com:Leafresh-2024/Leafresh-Backend.git'
                        ]]
                    ])
                }
            }
        }

        stage('Set Permissions') {
            steps {
                // 리소스 디렉토리에 대한 권한 및 소유자 설정
                sh 'chmod -R 775 leafresh_app/src/main/resources'
                sh 'chown -R jenkins:jenkins leafresh_app/src/main/resources'
            }
        }

        stage('Copy YAML File from Credentials') {
            steps {
                withCredentials([file(credentialsId: 'leafresh-yml', variable: 'BACKEND_YML')]) {
                    // 크리덴셜에서 받은 application.yml 파일을 해당 경로에 복사
                    sh "cp $BACKEND_YML $GIT_PROJECT/src/main/resources/application.yml"
                }
            }
        }

        stage('Build') {
            steps {
                dir("$GIT_PROJECT") {
                    sh 'chmod +x gradlew'  // Gradle Wrapper에 실행 권한 부여
                    sh "./gradlew clean build"  // Gradle로 프로젝트 빌드
                }
            }

            post {
                success {
                    echo '테스트 완료'  // 빌드 성공 시 메시지 출력
                }
                failure {
                    echo '테스트 실패'  // 빌드 실패 시 메시지 출력
                }
            }
        }

        stage("Build Docker Image") {
            steps {
                script {
                    dir("$GIT_PROJECT") {
                        // 현재 Git 커밋의 짧은 해시 값을 가져옴
                        gitCommit = sh(script: 'git rev-parse --short HEAD', returnStdout: true).trim()
                        // Docker 이미지 태그를 커밋 해시로 설정
                        def imageTag = "$DOCKER_IMAGE_NAME:${gitCommit}"
                        sh 'docker images'  // Docker 이미지 목록 출력
                        sh "docker build -t $imageTag ."  // Docker 이미지 빌드
                        env.IMAGE_TAG = imageTag  // 이미지 태그를 환경 변수로 설정
                    }
                }
            }
        }

        stage("Push Docker Image") {
            steps {
                script {
                    withCredentials([usernamePassword(credentialsId: "$DOCKER_CREDENTIALS_ID", passwordVariable: 'DOCKER_PASSWORD', usernameVariable: 'DOCKER_USERNAME')]) {
                        sh 'docker login -u $DOCKER_USERNAME -p $DOCKER_PASSWORD'  // Docker 레지스트리에 로그인
                        sh "docker push $DOCKER_IMAGE_NAME:${gitCommit}"  // Docker 이미지 푸시
                    }
                }
            }
        }

        stage('Deploy Docker Container') {
            steps {
                script {
                    sh '''
                    // 동일한 이름의 컨테이너가 실행 중이면 중지하고 제거
                    if [ "$(docker ps -q -f name=$DOCKER_CONTAINER_NAME)" ]; then
                        docker stop $DOCKER_CONTAINER_NAME
                        docker rm $DOCKER_CONTAINER_NAME
                    fi
                    '''
                    // 호스트의 포트를 컨테이너의 포트에 매핑하여 새로운 Docker 컨테이너 실행
                    sh "docker run -d -p $HOST_PORT:$CONTAINER_PORT --name $DOCKER_CONTAINER_NAME $DOCKER_IMAGE_NAME:${gitCommit}"
                }
            }
        }
    }

    post {
        always {
            sh 'docker logout'  // Docker 레지스트리에서 로그아웃
        }
    }
}

```

* Pipeline 구성완료!

## 4. Pipeline 가동

<img width="600" alt="스크린샷 2024-09-30 오후 12 00 04" src="https://github.com/user-attachments/assets/f45c4703-6d30-4964-9042-9dc777fe486d">

    - 지금 빌드 클릭

<img width="600" alt="스크린샷 2024-09-30 오후 12 01 05" src="https://github.com/user-attachments/assets/3464e608-6e2d-4d96-bb8d-2595f41e7a2b">
<br><br>

<img width="600" alt="스크린샷 2024-09-30 오후 12 14 05" src="https://github.com/user-attachments/assets/6f507a63-850d-4bdf-9efd-06306610088f">
<br><br>

<img width="600" alt="배포완료" src="https://github.com/user-attachments/assets/886e1aec-6f5f-4c86-b671-42215fac8086">
<br><br>

## 배포완료!

---

+ 작성자: 주순태