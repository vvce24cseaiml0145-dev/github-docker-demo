```groovy
pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'github-docker-demo'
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
                    docker build -t $DOCKER_IMAGE .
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
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin

                        docker tag $DOCKER_IMAGE $DOCKER_USER/$DOCKER_IMAGE:latest

                        docker push $DOCKER_USER/$DOCKER_IMAGE:latest

                        docker logout
                    '''
                }
            }
        }
    }
}
```
