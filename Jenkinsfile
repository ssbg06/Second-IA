
pipeline {
    agent any

    stages {
        stage('Checkout') {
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
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKERHUB_USER',
                        passwordVariable: 'DOCKERHUB_PASS'
                    )
                ]) {
                    bat '''
                        echo %DOCKERHUB_PASS% | docker login -u %DOCKERHUB_USER% --password-stdin
                        docker build -t %DOCKERHUB_USER%/second-ia:latest .
                        docker push %DOCKERHUB_USER%/second-ia:latest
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
    }
}
