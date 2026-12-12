pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Building Node.js application...'
                bat 'docker build -t elevatelabs-task1 .'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing application...'
                bat 'docker run --rm elevatelabs-task1 npm test'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying application...'
                bat '''
                    docker stop elevate-app || exit /b 0
                    docker rm elevate-app || exit /b 0
                    docker run -d --name elevate-app -p 3000:3000 elevatelabs-task1
                '''
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline completed successfully!'
        }
        failure {
            echo 'CI/CD Pipeline failed!'
        }
    }
}