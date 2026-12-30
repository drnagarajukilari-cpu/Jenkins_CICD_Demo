
pipeline {
    agent any

    triggers {
        pollSCM('H/2 * * * *')
    }

    stages {

        stage('Source Code Checkout') {
            steps {
                echo 'Getting source code from GitHub'
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Building Docker image'
                bat 'docker build -t jenkins-cicd-demo:latest .'
            }
        }

        stage('Deploy Website') {
            steps {
                echo 'Deploying website using Docker'

                script {
                    bat(
                        returnStatus: true,
                        script: 'docker rm -f jenkins-cicd-container'
                    )
                }

                bat 'docker run -d -p 8081:80 --name jenkins-cicd-container jenkins-cicd-demo:latest'
            }
        }

        stage('Verify Deployment') {
            steps {
                echo 'Checking Docker container'
                bat 'docker ps'
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline executed successfully!'
        }

        failure {
            echo 'CI/CD Pipeline failed. Check the console output.'
        }
    }
}
