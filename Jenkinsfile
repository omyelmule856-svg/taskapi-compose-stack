
pipeline {
    agent any

    environment {
        AWS_DEFAULT_REGION = 'ap-southeast-2'
        ECR_REGISTRY = '867133439550.dkr.ecr.ap-southeast-2.amazonaws.com'
        ECR_REPOSITORY = 'taskapi-backend'
    }

    stages {

        stage('Checkout Source Code') {
            steps {
                checkout scm
            }
        }

        stage('Login to Amazon ECR') {
            steps {
                sh '''
                    aws ecr get-login-password \
                    --region "$AWS_DEFAULT_REGION" |
                    docker login \
                    --username AWS \
                    --password-stdin "$ECR_REGISTRY"
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build \
                    -t "$ECR_REGISTRY/$ECR_REPOSITORY:$BUILD_NUMBER" \
                    -t "$ECR_REGISTRY/$ECR_REPOSITORY:latest" .
                '''
            }
        }

        stage('Push Docker Image') {
            steps {
                sh '''
                    docker push "$ECR_REGISTRY/$ECR_REPOSITORY:$BUILD_NUMBER"
                    docker push "$ECR_REGISTRY/$ECR_REPOSITORY:latest"
                '''
            }
        }
    }
}
