pipeline {
    agent any
    environment {
        DOCKERHUB_CREDENTIALS = credentials('DockerHub')
        IMAGE_NAME = 'nav8978/flask-portfolio'
    }

    stages {
        stage('Checkout Code') {
            steps {
                git 'https://github.com/GuntojuNaveen/flask-portfolio.git'
            }
        }

        stage('Run Lint Test') {
            steps {
                sh '''
                python3 -m venv .venv
            .venv/bin/python -m pip install flake8
            .venv/bin/flake8 . --exclude=.venv
            '''
                  }
            }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t $IMAGE_NAME:$BUILD_NUMBER .'
            }
        }

        stage('Push to DockerHub') {
            steps {
                script {
                    sh 'echo $DOCKERHUB_CREDENTIALS_PSW | docker login -u $DOCKERHUB_CREDENTIALS_USR --password-stdin'
                    sh 'docker push $IMAGE_NAME:$BUILD_NUMBER'
                }
            }
        }

        stage('Deploy to Stage') {
            steps {
                sh '''
            echo "Starting Docker deployment"

            docker rm -f flask-portfolio 2>/dev/null || true

            docker run -d \
                --name flask-portfolio \
                -p 5000:5000 \
                nav8978/flask-portfolio:4 \
                > /dev/null 2>&1 < /dev/null

            echo "Container started successfully"

            docker ps --filter "name=flask-portfolio"

            echo "Deployment completed"
        '''
            }
        }
    }

    post {
        success { echo '✅ Build, Test, and Deploy completed successfully!' }
        failure { echo '❌ Pipeline failed. Check logs.' }
    }
}
