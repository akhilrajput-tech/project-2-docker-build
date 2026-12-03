
pipeline {
    agent any

    environment {
        IMAGE_NAME = 'roothunter117/jenkins-hello-web'

        DOCKER = 'C:\\Users\\ethic\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe'

        DOCKER_HOST = 'npipe:////./pipe/dockerDesktopLinuxEngine'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
                echo 'GitHub checkout successful'
            }
        }

        stage('Check Docker') {
            steps {
                bat '''
                "%DOCKER%" --version
                "%DOCKER%" info
                '''
            }
        }

        stage('Build Image') {
            steps {
                bat '''
                "%DOCKER%" build -t %IMAGE_NAME%:%BUILD_NUMBER% .
                "%DOCKER%" tag %IMAGE_NAME%:%BUILD_NUMBER% %IMAGE_NAME%:latest
                '''
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_TOKEN'
                    )
                ]) {
                    bat '''
                    @echo off
                    powershell -NoProfile -NonInteractive -Command "$env:DOCKER_TOKEN | & $env:DOCKER -u $env:DOCKER_USER --password-stdin login"

                    if errorlevel 1 exit /b 1

                    "%DOCKER%" push %IMAGE_NAME%:%BUILD_NUMBER%

                    if errorlevel 1 exit /b 1

                    "%DOCKER%" push %IMAGE_NAME%:latest

                    if errorlevel 1 exit /b 1

                    "%DOCKER%" logout
                    '''
                }
            }
        }
    }

    post {
        always {
            bat '''
            "%DOCKER%" logout
            '''
        }

        success {
            echo 'Docker Image successfully pushed to Docker Hub!'
        }

        failure {
            echo 'Pipeline failed. Check Console Output.'
        }
    }
}
