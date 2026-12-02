pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'sanjana57/test-2'
        DOCKER_CREDENTIALS = 'dockerhub-credentials'
        DOCKER_EXE = 'C:\\Users\\geeth\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe'
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/gowdasanjanab5/test-2.git'
            }
        }

        stage('Build Application') {
            steps {
                echo 'Building the application...'
                bat 'dir'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat '"%DOCKER_EXE%" build -t %DOCKER_IMAGE%:latest .'
            }
        }

        stage('Push Docker Image') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    bat '"%DOCKER_EXE%" login -u %DOCKER_USER% -p %DOCKER_PASS%'
                    bat '"%DOCKER_EXE%" push %DOCKER_IMAGE%:latest'
                    bat '"%DOCKER_EXE%" logout'
                }
            }
        }
    }

    post {
        success {
            echo 'Pipeline executed successfully!'
        }

        failure {
            echo 'Pipeline execution failed!'
        }
    }
}
