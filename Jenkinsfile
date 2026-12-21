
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
                    throw "Docker version push failed"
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
