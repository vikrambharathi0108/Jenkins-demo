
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
                echo 'Building Jenkins Demo Project...'
                sh 'ls -la'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing project files...'
                sh 'test -f index.html'
                echo 'Test passed successfully!'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Jenkins Pipeline completed successfully!'
            }
        }
    }
}
