
pipeline {
    agent any

    triggers {
        githubPush()
    }

    environment {
        PATH = "/usr/local/bin:/opt/homebrew/bin:/usr/bin:/bin:/usr/sbin:/sbin:$PATH"

        IMAGE_REPO = "niku1432/natural-ci-cd-pipeline-ai"
        IMAGE_TAG  = "latest"
        IMAGE_NAME = "${IMAGE_REPO}:${IMAGE_TAG}"

        EC2_HOST = "13.203.210.224"
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Login to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'docker-cred',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login \
                            -u "$DOCKER_USER" \
                            --password-stdin
                    '''
                }
            }
        }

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

        stage('Deploy to EC2') {
            steps {
                sshagent(credentials: ['ubuntu-1']) {
                    sh """
                        ssh -o StrictHostKeyChecking=no \
                            ubuntu@${EC2_HOST} '

                            set -e

                            echo "Creating Docker network..."
                            docker network create pipeline-network || true

                            echo "Creating MongoDB volume..."
                            docker volume create pipeline-mongodb-data

                            echo "Starting MongoDB..."
                            if docker ps -a --format "{{.Names}}" | grep -qx mongo; then
                                docker start mongo
                            else
                                docker run -d \
                                    --name mongo \
                                    --restart unless-stopped \
                                    --network pipeline-network \
                                    -v pipeline-mongodb-data:/data/db \
                                    mongo:6
                            fi

                            echo "Waiting for MongoDB..."
                            sleep 5

                            echo "Pulling latest application image..."
                            docker pull ${IMAGE_NAME}

                            echo "Removing old application container..."
                            docker rm -f web || true

                            echo "Starting Natural CI/CD Pipeline AI..."
                            docker run -d \
                                -p 3001:5000 \
                                --name web \
                                --restart unless-stopped \
                                --network pipeline-network \
                                -e PORT=5000 \
                                -e MONGODB_URI=mongodb://mongo:27017/pipeline_sh \
                                ${IMAGE_NAME}

                            echo "Deployment completed!"
                            docker ps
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
            echo 'Deployment Successful!'
        }

        failure {
            echo 'Deployment Failed! Check Console Output.'
        }
    }
}
