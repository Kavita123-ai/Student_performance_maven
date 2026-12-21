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
            bat 'mvn org.sonarsource.scanner.maven:sonar-maven-plugin:5.3.0.6276:sonar -Dsonar.projectKey=student-result-management'
        }
    }
}

        stage('Docker Build') {
            steps {
                bat 'docker build -t YOUR_DOCKERHUB_USERNAME/student-result-management:latest .'
            }
        }

        // Docker login/push and Slack notification will be configured
        // after adding your own Jenkins credentials and Slack integration.
    }

    post {
        success {
            echo 'Pipeline completed successfully.'
        }
        failure {
            echo 'Pipeline failed. Check the stage logs.'
        }
    }
}
