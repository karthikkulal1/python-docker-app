pipeline {
    agent any

    environment {
        IMAGE_NAME = "karthikkulal10/python-app"
        IMAGE_TAG  = "v1"
        CONTAINER  = "python-app"
    }

    stages {

        stage('Checkout Code') {
            steps {
                echo "Code checked out from Jenkins workspace"
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                docker build -t $IMAGE_NAME:$IMAGE_TAG .
                '''
            }
        }

        stage('Push Image to Docker Hub') {
            steps {
                withDockerRegistry(credentialsId: 'dockerhub-creds', url: '') {
                    sh '''
                    docker push $IMAGE_NAME:$IMAGE_TAG
                    '''
                }
            }
        }

        stage('Deploy Container') {
            steps {
                sh '''
                docker rm -f $CONTAINER || true
                docker run -d --name $CONTAINER -p 5000:5000 $IMAGE_NAME:$IMAGE_TAG
                '''
            }
        }
    }

    post {
        success {
            echo "✅ Pipeline deployment successful"
        }
        failure {
            echo "❌ Pipeline deployment failed"
        }
    }
}
