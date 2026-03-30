pipeline {
    agent any

    environment {
        APP_NAME = "personal-website"
    }

    stages {

         stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/prabeshbuilds/WebsiteDeploy.git',
                    credentialsId: 'github-pat'
            }
        }


        stage('Cleanup Old Containers') {
            steps {
                sh '''
                    echo "Removing old containers..."
                    docker rm -f ${APP_NAME} || true
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    echo "Building Docker image..."
                    docker-compose build
                '''
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    echo "Starting container..."
                    docker-compose up -d
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    echo "Checking running containers..."
                    docker ps | grep ${APP_NAME} || echo "Container not running!"
                '''
            }
        }
    }

    post {
        success {
            echo '✅ Deployment succeeded!'
        }
        failure {
            echo '❌ Deployment failed!'
        }
    }
}
