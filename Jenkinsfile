
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'GitHub repository connected successfully!'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Building Docker image...'
                sh 'docker build -t jenkins-demo:latest -f DockerFile .'
            }
        }

        stage('Test') {
            steps {
                echo 'Checking Docker image...'
                sh 'docker image inspect jenkins-demo:latest'
                echo 'Docker image test passed!'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying application...'
                sh 'docker rm -f jenkins-demo-app || true'
                sh 'docker run -d --name jenkins-demo-app -p 8081:80 jenkins-demo:latest'
                echo 'Application deployed successfully!'
            }
        }
    }
}
