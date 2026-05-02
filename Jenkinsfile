pipeline {
    agent any

    environment {
        IMAGE_NAME = 'python-cicd-demo'
        CONTAINER_NAME = 'python-app'
    }

    stages {
        stage('Build') {
            steps {
                echo 'Building...'
                bat 'pip install -r requirements.txt'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing...'
                bat 'pytest test_app.py -v'
            }
        }

        stage('Docker Build') {
            steps {
                echo 'Building Docker image...'
                bat 'docker build -t %IMAGE_NAME%:latest .'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying container...'
                bat '''
                    docker stop %CONTAINER_NAME% || exit 0
                    docker rm %CONTAINER_NAME% || exit 0
                    docker run -d --name %CONTAINER_NAME% -p 5000:5000 %IMAGE_NAME%:latest
                '''
            }
        }
    }

    post {
        success { echo 'Pipeline succeeded!' }
        failure { echo 'Pipeline failed!' }
    }
}