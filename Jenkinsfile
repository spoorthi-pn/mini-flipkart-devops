pipeline {
    agent any

    stages {

        stage('Clone Repository') {
            steps {
                git 'https://github.com/spoorthi-pn/mini-flipkart-devops.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t flipkart-app .'
            }
        }

        stage('Remove Old Container') {
            steps {
                sh 'docker rm -f flipkart-container || true'
            }
        }

        stage('Run Docker Container') {
            steps {
                sh 'docker run -d -p 5000:5000 --name flipkart-container flipkart-app'
            }
        }
    }
}