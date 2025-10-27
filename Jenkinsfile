pipeline {
    agent any
    environment {
        AWS_REGION = 'ap-south-1'  // change as per your region
        IMAGE_REPO_NAME = 'jenkins-pipeline-app'
        ACCOUNT_ID = '641675856845'  // replace with your AWS account ID
        ECR_URL = "${ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/${IMAGE_REPO_NAME}"
    }
    stages {
        stage('Checkout Code') {
            steps {
                git branch: 'main', url: 'https://github.com/yourusername/devops-practice.git'
            }
        }
        stage('Login to AWS ECR') {
            steps {
                withAWS(credentials: 'aws-creds', region: "${AWS_REGION}") {
                    sh 'aws ecr get-login-password --region $AWS_REGION | docker login --username AWS --password-stdin $ECR_URL'
                }
            }
        }
        stage('Build Docker Image') {
            steps {
                script {
                    sh 'docker build -t $ECR_URL:latest day3/'
                }
            }
        }
        stage('Push to ECR') {
            steps {
                script {
                    sh 'docker push $ECR_URL:latest'
                }
            }
        }
    }
}
