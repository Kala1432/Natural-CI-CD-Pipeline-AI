
pipeline {
    agent any

    triggers {
        githubPush()
    }

    environment {
        PATH = "/usr/local/bin:/opt/homebrew/bin:/usr/bin:/bin:/usr/sbin:/sbin:$PATH"
        IMAGE_REPO = "niku1432/natural-ci-cd-pipeline-ai"
        IMAGE_TAG = "latest"
        IMAGE_NAME = "${IMAGE_REPO}:${IMAGE_TAG}"
        EC2_HOST = "13.203.210.224"
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        // FIRST: Login to Docker Hub
        stage('Login to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'docker-cred',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login \
                            -u "$DOCKER_USER" --password-stdin
                    '''
                }
            }
        }

        // SECOND: Build and push
        stage('Build and Push Docker Image') {
            steps {
                sh '''
                    docker buildx build \
                        --platform linux/amd64 \
                        --push \
                        -t "$IMAGE_NAME" .
                '''
            }
        }

        // THIRD: Deploy to EC2
        stage('Deploy to EC2') {
            steps {
                sshagent(credentials: ['ubuntu-1']) {
                    sh """
                        ssh -o StrictHostKeyChecking=no \
                            ubuntu@${EC2_HOST} '
                            docker network create pipeline-network || true
                            docker volume create pipeline-mongodb-data || true
                            docker rm -f mongo || true
                            docker run -d --name mongo \
                                --restart unless-stopped \
                                --network pipeline-network \
                                -v pipeline-mongodb-data:/data/db mongo:6

                            sleep 5

                            docker pull ${IMAGE_NAME}

                            docker stop web || true
                            docker rm web || true

                            docker run -d \
                                -p 8080:5000 \
                                -p 5001:5000 \
                                --name web \
                                --restart unless-stopped \
                                --network pipeline-network \
                                -e MONGODB_URI=mongodb://mongo:27017/pipeline_sh \
                                ${IMAGE_NAME}
                        '
                    """
                }
            }
        }
    }

    post {
        always {
            sh 'docker logout || true'
        }

        success {
            echo "Deployment Successful"
        }

        failure {
            echo "Deployment Failed"
        }
    }
}
