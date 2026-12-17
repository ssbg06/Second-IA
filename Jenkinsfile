
pipeline {
    agent any

    tools {
        jdk 'JDK-25'
        maven 'Maven-3.10.0'
    }

    stages {

        // Stage 1: Checkout from GitHub
        stage('GitHub Checkout') {
            steps {
                echo 'Checking out Second-IA from GitHub'
                checkout scm
            }
        }

        // Stage 2: Build and Test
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

        // Stage 3: SonarQube Code Analysis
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

        // Stage 4: Docker Build and Push
        stage('Docker Build and Push') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKERHUB_USER',
                        passwordVariable: 'DOCKERHUB_PASS'
                    )
                ]) {
                    bat '''
                        powershell -NoProfile -NonInteractive -Command "$env:DOCKERHUB_PASS | docker login --username $env:DOCKERHUB_USER --password-stdin"

                        if errorlevel 1 exit /b 1

                        docker build -t "%DOCKERHUB_USER%/second-ia:latest" .

                        if errorlevel 1 exit /b 1

                        docker push "%DOCKERHUB_USER%/second-ia:latest"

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
