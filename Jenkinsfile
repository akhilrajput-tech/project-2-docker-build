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

            powershell -NoProfile -NonInteractive -Command "$env:DOCKER_TOKEN | & $env:DOCKER login -u $env:DOCKER_USER --password-stdin"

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
