pipeline {
    agent { label 'Node' }

    environment {
        DOCKER_USER  = "yash7689"
        IMAGE_TAG    = "${BUILD_NUMBER}"
        CLUSTER_NAME = "wanderlust"
        AWS_REGION   = "ap-south-1"
    }

    stages {
        stage('Checkout Code') {
            steps {
                git branch: 'main', url: 'https://github.com' + 'yashhole76/Wanderlust-Mega-Project.git'
            }
        }

        stage('Build & Push Docker Images') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'docker-cred', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin

                        docker build -t $DOCKER_USER/wanderlust-backend:$IMAGE_TAG ./backend
                        docker push $DOCKER_USER/wanderlust-backend:$IMAGE_TAG

                        docker build -t $DOCKER_USER/wanderlust-frontend:$IMAGE_TAG ./frontend
                        docker push $DOCKER_USER/wanderlust-frontend:$IMAGE_TAG
                    '''
                }
            }
        }

        stage('Update Kubernetes Manifests') {
            steps {
                sh '''
                    sed -i "s|image: .*backend.*|image: $DOCKER_USER/wanderlust-backend:$IMAGE_TAG|g" kubernetes/*.yaml
                    sed -i "s|image: .*frontend.*|image: $DOCKER_USER/wanderlust-frontend:$IMAGE_TAG|g" kubernetes/*.yaml
                '''
            }
        }

        stage('Deploy to AWS EKS') {
            steps {
                sh '''
                    aws eks update-kubeconfig --name $CLUSTER_NAME --region $AWS_REGION
                    kubectl apply -f kubernetes/
                '''
            }
        }
    }

    post {
        always {
            sh 'docker system prune -f'
        }
    }
}
