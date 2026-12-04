
pipeline {
    agent any

    parameters {
        choice(
            name: 'AWS_REGION',
            choices: ['ap-south-1', 'ap-southeast-1', 'us-east-1'],
            description: 'AWS region containing the ECR repository'
        )

        string(
            name: 'AWS_ACCOUNT_ID',
            defaultValue: '789005345642',
            description: '12-digit AWS account ID'
        )

        string(
            name: 'ECR_REPOSITORY_NAME',
            defaultValue: 'spendwise-frontend',
            description: 'ECR repository name'
        )
    }

    environment {
        IMAGE_NAME = 'spendwise-frontend'
        AWS_CREDENTIALS_ID = 'aws-spendwise-ecr'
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
                    set -eu

                    echo "===== GIT ====="
                    git --version

                    echo "===== DOCKER ====="
                    docker version

                    echo "===== DOCKER COMPOSE ====="
                    docker compose version

                    echo "===== AWS CLI ====="
                    aws --version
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

                    env.GIT_SHA_BUILD_TAG =
                        "${env.GIT_SHA}-${env.BUILD_NUMBER}"

                    echo "Git Commit SHA: ${env.GIT_SHA}"
                    echo "Build Number: ${env.BUILD_NUMBER}"
                    echo "Git SHA Build Tag: ${env.GIT_SHA_BUILD_TAG}"
                }
            }
        }

        stage('Validate AWS Parameters') {
            steps {
                script {
                    if (!(params.AWS_ACCOUNT_ID ==~ /^[0-9]{12}$/)) {
                        error('Invalid AWS Account ID. It must contain 12 digits.')
                    }

                    if (!(params.ECR_REPOSITORY_NAME ==~ /^[a-z0-9]+([._-][a-z0-9]+)*$/)) {
                        error('Invalid ECR repository name.')
                    }

                    env.ECR_REGISTRY =
                        "${params.AWS_ACCOUNT_ID}.dkr.ecr.${params.AWS_REGION}.amazonaws.com"

                    env.ECR_REPOSITORY =
                        "${env.ECR_REGISTRY}/${params.ECR_REPOSITORY_NAME}"

                    echo "AWS Region: ${params.AWS_REGION}"
                    echo "AWS Account: ${params.AWS_ACCOUNT_ID}"
                    echo "ECR Repository: ${env.ECR_REPOSITORY}"
                }
            }
        }

        stage('Build Angular Docker Image') {
            steps {
                sh '''
                    set -eu

                    echo "Building Angular application using Node.js 22..."
                    echo "Building optimized Nginx Docker image..."

                    docker build \
                      -t ${IMAGE_NAME}:${BUILD_NUMBER} \
                      -t ${IMAGE_NAME}:${GIT_SHA_BUILD_TAG} \
                      .
                '''
            }
        }

        stage('Verify Docker Image') {
            steps {
                sh '''
                    set -eu

                    echo "===== BUILD NUMBER TAG ====="
                    docker image inspect ${IMAGE_NAME}:${BUILD_NUMBER}

                    echo "===== GIT SHA TAG ====="
                    docker image inspect ${IMAGE_NAME}:${GIT_SHA_BUILD_TAG}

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

        stage('Authenticate and Verify AWS Account') {
            steps {
                withCredentials([
                    [
                        $class: 'AmazonWebServicesCredentialsBinding',
                        credentialsId: "${AWS_CREDENTIALS_ID}"
                    ]
                ]) {
                    sh '''
                        set -eu

                        echo "===== VERIFY AWS IDENTITY ====="

                        ACTUAL_ACCOUNT_ID=$(aws sts get-caller-identity \
                            --query Account \
                            --output text \
                            --region ${AWS_REGION})

                        echo "Authenticated AWS Account: ${ACTUAL_ACCOUNT_ID}"
                        echo "Selected AWS Account: ${AWS_ACCOUNT_ID}"

                        if [ "$ACTUAL_ACCOUNT_ID" != "$AWS_ACCOUNT_ID" ]; then
                            echo "ERROR: AWS account mismatch."
                            exit 1
                        fi

                        echo "===== VERIFY ECR REPOSITORY ====="

                        aws ecr describe-repositories \
                            --repository-names ${ECR_REPOSITORY_NAME} \
                            --region ${AWS_REGION}

                        echo "===== ECR LOGIN ====="

                        aws ecr get-login-password \
                            --region ${AWS_REGION} | \
                        docker login \
                            --username AWS \
                            --password-stdin ${ECR_REGISTRY}

                        echo "AWS authentication and ECR login successful."
                    '''
                }
            }
        }

        stage('Tag Images for ECR') {
            steps {
                sh '''
                    set -eu

                    echo "===== TAG BUILD NUMBER IMAGE ====="

                    docker tag \
                      ${IMAGE_NAME}:${BUILD_NUMBER} \
                      ${ECR_REPOSITORY}:${BUILD_NUMBER}

                    echo "===== TAG GIT SHA IMAGE ====="

                    docker tag \
                      ${IMAGE_NAME}:${GIT_SHA_BUILD_TAG} \
                      ${ECR_REPOSITORY}:${GIT_SHA_BUILD_TAG}

                    docker images ${ECR_REPOSITORY}
                '''
            }
        }

        stage('Push Images to ECR') {
            steps {
                sh '''
                    set -eu

                    echo "===== PUSH BUILD NUMBER IMAGE ====="

                    docker push ${ECR_REPOSITORY}:${BUILD_NUMBER}

                    echo "===== PUSH GIT SHA IMAGE ====="

                    docker push ${ECR_REPOSITORY}:${GIT_SHA_BUILD_TAG}

                    echo "Both frontend images pushed successfully."
                '''
            }
        }

        stage('Verify Images in ECR') {
            steps {
                withCredentials([
                    [
                        $class: 'AmazonWebServicesCredentialsBinding',
                        credentialsId: "${AWS_CREDENTIALS_ID}"
                    ]
                ]) {
                    sh '''
                        set -eu

                        echo "===== VERIFY IMAGES IN ECR ====="

                        aws ecr describe-images \
                            --repository-name ${ECR_REPOSITORY_NAME} \
                            --region ${AWS_REGION} \
                            --query 'imageDetails[].imageTags' \
                            --output table

                        echo "===== VERIFY BUILD NUMBER TAG ====="

                        aws ecr describe-images \
                            --repository-name ${ECR_REPOSITORY_NAME} \
                            --image-ids imageTag=${BUILD_NUMBER} \
                            --region ${AWS_REGION}

                        echo "===== VERIFY GIT SHA TAG ====="

                        aws ecr describe-images \
                            --repository-name ${ECR_REPOSITORY_NAME} \
                            --image-ids imageTag=${GIT_SHA_BUILD_TAG} \
                            --region ${AWS_REGION}

                        echo "ECR image verification successful."
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'SpendWise Frontend CI and ECR Push completed successfully.'

            echo "ECR Image: ${env.ECR_REPOSITORY}:${env.BUILD_NUMBER}"
            echo "Git SHA Image: ${env.ECR_REPOSITORY}:${env.GIT_SHA_BUILD_TAG}"
        }

        failure {
            echo 'SpendWise Frontend CI failed. Check the console output.'
        }

        always {
            echo "Build Number: ${env.BUILD_NUMBER}"
            echo "Git Commit SHA: ${env.GIT_SHA ?: 'Not available'}"
            echo "AWS Region: ${params.AWS_REGION}"
            echo "ECR Repository: ${env.ECR_REPOSITORY ?: 'Not available'}"
        }
    }
}
