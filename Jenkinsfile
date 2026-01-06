pipeline {
  agent any

  environment {
    AWS_REGION = "us-east-1"
    AWS_CREDENTIALS = credentials('aws-creds')
    BACKEND_REPO = "864723396931.dkr.ecr.us-east-1.amazonaws.com/ecs-backend"
    FRONTEND_REPO = "864723396931.dkr.ecr.us-east-1.amazonaws.com/ecs-frontend"
  }

  stages {

    stage('Configure AWS') {
      steps {
        sh '''
          aws configure set aws_access_key_id $AWS_CREDENTIALS_USR
          aws configure set aws_secret_access_key $AWS_CREDENTIALS_PSW
          aws configure set default.region $AWS_REGION
        '''
      }
    }

    stage('Login to ECR') {
      steps {
        sh '''
          aws ecr get-login-password --region $AWS_REGION \
          | docker login --username AWS --password-stdin 864723396931.dkr.ecr.$AWS_REGION.amazonaws.com
        '''
      }
    }

    stage('Build Docker Images') {
      steps {
        sh '''
          docker build -t backend ./backend
          docker build -t frontend ./frontend
        '''
      }
    }

    stage('Tag & Push Images') {
      steps {
        sh '''
          docker tag backend:latest $BACKEND_REPO:latest
          docker tag frontend:latest $FRONTEND_REPO:latest

          docker push $BACKEND_REPO:latest
          docker push $FRONTEND_REPO:latest
        '''
      }
    }

    stage('Deploy to ECS') {
      steps {
        sh '''
          aws ecs update-service \
            --cluster ecs-fullstack-cluster \
            --service ecs-backend-service \
            --force-new-deployment

          aws ecs update-service \
            --cluster ecs-fullstack-cluster \
            --service ecs-frontend-service \
            --force-new-deployment
        '''
      }
    }
  }
}
