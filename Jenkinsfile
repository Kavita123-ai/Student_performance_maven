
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
                        credentialsId: 'dockerhub-new',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    powershell '''
                        $ErrorActionPreference = "Stop"

                        $docker = "C:\\Users\\nanda\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe"

                        $env:DOCKER_PASS | & $docker login -u $env:DOCKER_USER --password-stdin

                        if ($LASTEXITCODE -ne 0) {
                            throw "Docker login failed"
                        }

                        & $docker build -t "$env:DOCKER_USER/student-result-management:$env:BUILD_NUMBER" -t "$env:DOCKER_USER/student-result-management:latest" .

                        if ($LASTEXITCODE -ne 0) {
                            throw "Docker build failed"
                        }

                        & $docker push "$env:DOCKER_USER/student-result-management:$env:BUILD_NUMBER"

                        if ($LASTEXITCODE -ne 0) {
                            throw "Docker push failed"
                        }

                        & $docker push "$env:DOCKER_USER/student-result-management:latest"

                        if ($LASTEXITCODE -ne 0) {
                            throw "Docker latest push failed"
                        }

                        & $docker logout
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Maven, SonarQube and Docker Hub completed!'
        }

        failure {
            echo 'FAILURE: Check the failed pipeline stage.'
        }
    }
}
