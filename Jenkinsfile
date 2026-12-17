pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'github-docker-demo'
        DOCKER = '/Users/vshashikanth/.docker/bin/docker'
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Code fetched from GitHub'
            }
        }

        stage('Build') {
            steps {
                echo 'Building Java application using Maven'
                sh '/opt/homebrew/bin/mvn clean package'
            }
        }

        stage('Docker Build') {
            steps {
                echo 'Building Docker image'
                sh '''
                    export PATH="/Users/vshashikanth/.docker/bin:$PATH"
                    "$DOCKER" build -t "$DOCKER_IMAGE" .
                '''
            }
        }

        stage('Docker Hub Push') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    sh '''
                        export PATH="/Users/vshashikanth/.docker/bin:$PATH"

                        echo "$DOCKER_PASS" | "$DOCKER" login -u "$DOCKER_USER" --password-stdin

                        "$DOCKER" tag "$DOCKER_IMAGE" "$DOCKER_USER/$DOCKER_IMAGE:latest"

                        "$DOCKER" push "$DOCKER_USER/$DOCKER_IMAGE:latest"

                        "$DOCKER" logout
                    '''
                }
            }
        }
    }
}
