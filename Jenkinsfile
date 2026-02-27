pipeline {
    agent any

    environment {
        AWS_REGION = "ap-south-1"
        ECR_REPO = "<ACCOUNT_ID>.dkr.ecr.ap-south-1.amazonaws.com/java-eks-app"
    }

    stages {

        stage('Checkout') {
            steps {
                echo "Use your GitHub repo URL here"
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t java-eks-app .'
            }
        }

        stage('Push to ECR') {
            steps {
                sh '''
                docker tag java-eks-app:latest $ECR_REPO:latest
                docker push $ECR_REPO:latest
                '''
            }
        }

        stage('Deploy to EKS') {
            steps {
                sh 'kubectl apply -f k8s/deployment.yaml'
                sh 'kubectl apply -f k8s/service.yaml'
            }
        }
    }
}
