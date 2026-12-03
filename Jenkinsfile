pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                checkout scm
                echo 'GitHub code downloaded successfully'
            }
        }

        stage('Check Docker') {
            steps {
                bat '''
                "C:\\Users\\ethic\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" --version
                '''
            }
        }

        stage('Build Image') {
            steps {
                bat '''
                "C:\\Users\\ethic\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" build -t project2-web:v1 .
                '''
            }
        }

        stage('List Image') {
            steps {
                bat '''
                "C:\\Users\\ethic\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" images
                '''
            }
        }
    }

    post {
        success {
            echo 'Project 2 Pipeline Completed Successfully!'
        }

        failure {
            echo 'Pipeline failed. Check console output.'
        }
    }
}
