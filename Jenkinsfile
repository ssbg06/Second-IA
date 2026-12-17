```groovy
stage('Docker Build and Push') {
    steps {
        withCredentials([
            string(
                credentialsId: 'dockerhub-credentials',
                variable: 'DOCKERHUB_PASS'
            )
        ]) {
            bat '''
                powershell -NoProfile -NonInteractive -Command "$env:DOCKERHUB_PASS | & 'C:\\Users\\Student-A\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe' login --username sadhana1230 --password-stdin"

                if errorlevel 1 exit /b 1

                "C:\\Users\\Student-A\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" build -t sadhana1230/second-ia:latest .

                if errorlevel 1 exit /b 1

                "C:\\Users\\Student-A\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" push sadhana1230/second-ia:latest

                if errorlevel 1 exit /b 1

                "C:\\Users\\Student-A\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" logout
            '''
        }
    }
}
```
