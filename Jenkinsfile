
pipeline {
    agent any

    environment {
        IMAGE_NAME = 'spendwise-frontend'
    }

    options {
        timestamps()
        disableConcurrentBuilds()
        skipDefaultCheckout(true)
        timeout(time: 30, unit: 'MINUTES')
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Environment Verification') {
            steps {
                sh '''
                    echo "===== GIT ====="
                    git --version

                    echo "===== DOCKER ====="
                    docker version

                    echo "===== DOCKER COMPOSE ====="
                    docker compose version
                '''
            }
        }

        stage('Generate Image Tags') {
            steps {
                script {
                    env.GIT_SHA = sh(
                        script: 'git rev-parse --short=12 HEAD',
                        returnStdout: true
                    ).trim()

                    echo "Git Commit SHA: ${env.GIT_SHA}"
                    echo "Jenkins Build: ${env.BUILD_NUMBER}"
                }
            }
        }

        stage('Build Angular Docker Image') {
            steps {
                sh '''
                    echo "Building Angular application using Node.js 22..."
                    echo "Building optimized Nginx Docker image..."

                    docker build \
                      -t ${IMAGE_NAME}:${BUILD_NUMBER} \
                      -t ${IMAGE_NAME}:${GIT_SHA} \
                      -t ${IMAGE_NAME}:latest \
                      .
                '''
            }
        }

        stage('Verify Docker Image') {
            steps {
                sh '''
                    echo "===== BUILD NUMBER TAG ====="
                    docker image inspect ${IMAGE_NAME}:${BUILD_NUMBER}

                    echo "===== GIT SHA TAG ====="
                    docker image inspect ${IMAGE_NAME}:${GIT_SHA}

                    echo "===== LATEST TAG ====="
                    docker image inspect ${IMAGE_NAME}:latest

                    echo "===== FRONTEND FILE CHECK ====="
                    docker run --rm ${IMAGE_NAME}:${BUILD_NUMBER} \
                      sh -c 'test -s /usr/share/nginx/html/index.html'

                    echo "===== NGINX CONFIGURATION CHECK ====="
                    docker run --rm ${IMAGE_NAME}:${BUILD_NUMBER} nginx -t

                    echo "===== GENERATED IMAGES ====="
                    docker images ${IMAGE_NAME}
                '''
            }
        }
    }

    post {
        success {
            echo 'SpendWise Frontend CI completed successfully.'
        }

        failure {
            echo 'SpendWise Frontend CI failed. Check the console output.'
        }

        always {
            echo "Build Number: ${env.BUILD_NUMBER}"
            echo "Git Commit SHA: ${env.GIT_SHA ?: 'Not available'}"
        }
    }
}
