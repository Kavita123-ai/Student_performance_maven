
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
                    powershell '''
                        $docker = "C:\\Users\\nanda\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe"

                        $env:DOCKER_PASS | & $docker login --username $env:DOCKER_USER --password-stdin

                        if ($LASTEXITCODE -ne 0) {
                            throw "Docker Hub login failed"
                        }

                        & $docker build -t "$($env:DOCKER_USER)/student-result-management:$env:BUILD_NUMBER" -t "$($env:DOCKER_USER)/student-result-management:latest" .

                        if ($LASTEXITCODE -ne 0) {
                            throw "Docker image build failed"
                        }

                        & $docker push "$($env:DOCKER_USER)/student-result-management:$env:BUILD_NUMBER"

                        if ($LASTEXITCODE -ne 0) {
                            throw "Docker image push failed"
                        }

                        & $docker push "$($env:DOCKER_USER)/student-result-management:latest"

                        if ($LASTEXITCODE -ne 0) {
                            throw "Docker latest image push failed"
                        }

                        & $docker logout
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Docker image successfully pushed to Docker Hub!'
        }

        failure {
            echo 'FAILURE: Pipeline failed. Check the failed stage.'
        }
    }
}
