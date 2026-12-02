pipeline {
agent any

environment {
DOCKER_IMAGE = 'sindhuuu12/expt5.12'
DOCKER_CREDENTIALS = 'dockerhub_credentials'
}


stages {
    stage('Checkout') {
        steps {
            git branch: 'main',
                url: 'https://github.com/Sindhurani-C/expt5.git'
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
            bat '"C:\\Users\\Lenovo\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" build -t sindhuuu12/expt5.12:latest .'
        }
    }

    stage('Docker Login') {
        steps {
            withCredentials([usernamePassword(
                credentialsId: 'docker-credentials',
                usernameVariable: 'DOCKER_USER',
                passwordVariable: 'DOCKER_PASSWORD'
            )]) {
                bat 'echo %DOCKER_PASSWORD% | "C:\\Users\\Lenovo\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" login -u %DOCKER_USER% --password-stdin'
            }
        }
    }

    stage('Push Docker Image') {
        steps {
            bat '"C:\\Users\\Lenovo\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" push sindhuuu12/expt5.12:latest'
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



