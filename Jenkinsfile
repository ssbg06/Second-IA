```groovy
pipeline {
    agent any

    tools {
        jdk 'JDK-25'
        maven 'Maven-3.10.0'
    }

    stages {

        stage('GitHub Checkout') {
            steps {
                echo 'Checking out Second-IA from GitHub'
                checkout scm
            }
        }

        stage('Build and Test') {
            steps {
                bat 'mvn clean verify'
            }
            post {
                always {
                    junit 'target/surefire-reports/*.xml'
                }
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube-Local') {
                    bat '''
                        mvn sonar:sonar ^
                        -Dsonar.projectKey=Second-IA ^
                        -Dsonar.projectName=Second-IA
                    '''
                }
            }
        }

        stage('Docker Build and Push') {
            steps {
                withCredentials([
                    string(
                        credentialsId: 'dockerhub-credentials',
                        variable: 'DOCKERHUB_PASS'
                    )
                ]) {
                    bat '''
                        docker login -u sadhana1230 --password-stdin < nul
                    '''
                    bat '''
                        powershell -NoProfile -NonInteractive -Command "$env:DOCKERHUB_PASS | docker login --username sadhana1230 --password-stdin"

                        if errorlevel 1 exit /b 1

                        docker build -t sadhana1230/second-ia:latest .

                        if errorlevel 1 exit /b 1

                        docker push sadhana1230/second-ia:latest

                        if errorlevel 1 exit /b 1

                        docker logout
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Second-IA Pipeline Completed Successfully!'
        }

        failure {
            echo 'Second-IA Pipeline Failed!'
        }

        always {
            echo 'Pipeline execution finished.'
        }
    }
}
```
