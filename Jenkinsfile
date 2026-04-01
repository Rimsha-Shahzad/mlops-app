pipeline {
    agent any
    stages {
        stage('Build Docker Image') {
            steps {
                script {
                    docker.build('app')
                }
            }
        }
        stage('Run Container') {
            steps {
                script {
                    docker.image('app').run('-d -p 80:80')
                }
            }
        }
    }
    post {
        success {
            echo 'Deployment Successful! Application is running.'
        }
    }
}