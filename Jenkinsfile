pipeline {
    agent any
    
    environment {
        REPO_URL = 'https://github.com/marioGitW/jenkins-docker-pipeline.git'
        IMAGE_NAME = '<docker-username>/jenkins-demo'
        IMAGE_TAG = "v${BUILD_NUMBER}"
        DOCKER_CREDENTIALS = credentials('docker-hub-credentials')
    }
    
    stages {
        stage('Clone Repository') {
            steps {
                echo '========== STAGE 1: Clone Repository =========='
                git branch: 'main', url: "${REPO_URL}"
                sh 'echo "Repository cloned successfully"'
                sh 'ls -la'
                echo "Current working directory: $(pwd)"
            }
        }
        
        stage('Build Image') {
            steps {
                echo '========== STAGE 2: Build Image =========='
                sh 'echo "Building Docker image: ${IMAGE_NAME}:${IMAGE_TAG}"'
                sh 'docker build -t ${IMAGE_NAME}:${IMAGE_TAG} .'
                sh 'docker images | grep ${IMAGE_NAME}'
                echo "Docker image built successfully"
            }
        }
        
        stage('Push Image') {
            steps {
                echo '========== STAGE 3: Push Image =========='
                sh 'echo "Login to Docker Hub..."'
                sh 'echo $DOCKER_CREDENTIALS_PSW | docker login -u $DOCKER_CREDENTIALS_USR --password-stdin'
                sh 'docker push ${IMAGE_NAME}:${IMAGE_TAG}'
                sh 'docker tag ${IMAGE_NAME}:${IMAGE_TAG} ${IMAGE_NAME}:latest'
                sh 'docker push ${IMAGE_NAME}:latest'
                echo "Docker image pushed successfully"
            }
        }
    }
    
    post {
        success {
            echo '========== PIPELINE SUCCESS =========='
            echo "Pipeline completed successfully!"
            echo "Image: ${IMAGE_NAME}:${IMAGE_TAG}"
        }
        failure {
            echo '========== PIPELINE FAILED =========='
            echo "Pipeline execution failed. Please check logs above."
        }
    }
}
