
pipeline {
    agent any

    environment {
        DOCKER = 'C:\\Users\\ethic\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe'
        IMAGE_NAME = 'roothunter117/jenkins-hello-web'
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
                echo 'Docker image built successfully'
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

                        echo Logging in to Docker Hub...

                        powershell -NoProfile -NonInteractive -Command "$env:DOCKER_TOKEN | & $env:DOCKER login -u $env:DOCKER_USER --password-stdin"

                        if errorlevel 1 exit /b 1

                        echo Pushing Docker image...

                        "%DOCKER%" push %IMAGE_NAME%:%BUILD_NUMBER%

                        if errorlevel 1 exit /b 1

                        "%DOCKER%" push %IMAGE_NAME%:latest

                        if errorlevel 1 exit /b 1

                        echo Docker Hub Push Successful!

                        "%DOCKER%" logout
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }

        failure {
            bat '''
                "%DOCKER%" logout
            '''
            echo 'Pipeline failed. Check Console Output.'
        }

        always {
            echo 'Jenkins Pipeline execution finished.'
        }
    }
}
