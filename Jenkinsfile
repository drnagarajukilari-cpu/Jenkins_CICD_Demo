
pipeline {
    agent any

    stages {
        stage('Checkout Source Code') {
            steps {
                checkout scm
                echo 'GitHub checkout successful'
            }
        }

        stage('Test Docker Access') {
            steps {
                bat '"C:\\Users\\Nagaraju\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" --version'
            }
        }
    }
}
