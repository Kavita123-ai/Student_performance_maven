
pipeline {
    agent any

    tools {
        maven 'Maven3'
    }

    stages {

        stage('GitHub Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build and Test') {
            steps {
                bat 'mvn clean package'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube-Local') {
                    bat 'mvn org.sonarsource.scanner.maven:sonar-maven-plugin:5.3.0.6276:sonar -Dsonar.projectKey=student-performance-maintance'
                }
            }
        }

        stage('Docker Build and Push') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    bat '''
                    echo %DOCKER_PASS% | "C:\\Users\\nanda\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" login -u "%DOCKER_USER%" --password-stdin

                    "C:\\Users\\nanda\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" build -t "%DOCKER_USER%/student-result-management:%BUILD_NUMBER%" -t "%DOCKER_USER%/student-result-management:latest" .

                    "C:\\Users\\nanda\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" push "%DOCKER_USER%/student-result-management:%BUILD_NUMBER%"

                    "C:\\Users\\nanda\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" push "%DOCKER_USER%/student-result-management:latest"

                    "C:\\Users\\nanda\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" logout
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Docker image pushed to Docker Hub!'
        }

        failure {
            echo 'FAILURE: Check the failed pipeline stage.'
        }
    }
}
