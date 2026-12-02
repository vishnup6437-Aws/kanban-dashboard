pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'vishnup1208/kanban-dashboard'
        DOCKER_CREDENTIALS = 'dockerhub-creds'
        APP_CONTAINER = 'kanban-app'
        APP_PORT = '8081'
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out source code from GitHub'
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    env.IMAGE_TAG = "${env.BUILD_NUMBER}-${sh(script: 'git rev-parse --short=7 HEAD', returnStdout: true).trim()}"

                    sh """
                        docker build -t ${env.DOCKER_IMAGE}:${env.IMAGE_TAG} .
                    """
                }
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: env.DOCKER_CREDENTIALS,
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASSWORD'
                )]) {
                    sh '''
                        echo "$DOCKER_PASSWORD" | docker login \
                            --username "$DOCKER_USER" \
                            --password-stdin

                        docker push "$DOCKER_IMAGE:$IMAGE_TAG"

                        docker logout
                    '''
                }
            }
        }

        stage('Deploy on EC2') {
            steps {
                sh """
                    docker pull ${env.DOCKER_IMAGE}:${env.IMAGE_TAG}

                    docker stop ${env.APP_CONTAINER} || true
                    docker rm ${env.APP_CONTAINER} || true

                    docker run -d \
                        --name ${env.APP_CONTAINER} \
                        --restart unless-stopped \
                        --memory="512m" \
                        --cpus="0.50" \
                        -p ${env.APP_PORT}:8080 \
                        ${env.DOCKER_IMAGE}:${env.IMAGE_TAG}
                """
            }
        }

        stage('Health Check') {
            steps {
                sh """
                    sleep 10
                    docker ps
                    curl --fail --silent --show-error http://localhost:${env.APP_PORT}/
                """
            }
        }
    }

    post {
        success {
            echo 'Kanban application deployed successfully!'
        }
        failure {
            echo 'Pipeline failed. Check Jenkins Console Output.'
        }
    }
}
