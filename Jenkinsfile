pipeline {
    agent any

    environment {
        IMAGE_NAME = "aasthaghosh/jenkins"
       
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                bat 'npm install'
            }
        }

        stage('Dependency Scan') {
            steps {
                bat 'npm audit --audit-level=high'
            }
        }

        stage('Secret Scan') {
            steps {
                bat 'gitleaks detect --source .'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t %IMAGE_NAME%:%BUILD_NUMBER% .'
            }
        }

        stage('Image Scan') {
            steps {
                bat 'trivy image --exit-code 1 --severity HIGH,CRITICAL %IMAGE_NAME%:%BUILD_NUMBER%'
            }
        }

        stage('Docker Login') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    bat 'docker login -u %DOCKER_USER% -p %DOCKER_PASS%'
                }
            }
        }

        stage('Push Image') {
            steps {
                bat 'docker push %IMAGE_NAME%:%BUILD_NUMBER%'
            }
        }
    }

    post {
        success {
            echo 'Secure Image Published'
        }

        failure {
            echo 'Security Check Failed'
        }
    }
}