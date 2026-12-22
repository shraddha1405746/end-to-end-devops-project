pipeline {
    agent any

    environment {
        IMAGE = "shraddha1611/devops-app"
        TAG = "${BUILD_NUMBER}"
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/shraddha1405746/end-to-end-devops-project.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t $IMAGE:$TAG .'
            }
        }

        stage('Push Image') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    sh '''
                    echo "$DOCKER_PASS" |
                    docker login -u "$DOCKER_USER" --password-stdin
                    docker push $IMAGE:$TAG
                    docker logout
                    '''
                }
            }
        }

        stage('Deploy Kubernetes') {
            steps {
                sh '''
                kubectl set image deployment/devops-app \
                devops-app=$IMAGE:$TAG \
                  -n devops-project

                kubectl rollout status deployment/devops-app \
                  -n devops-project
                '''
            }
        }
    }
}
