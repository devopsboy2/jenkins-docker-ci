pipeline {
    agent { label 'docker-agent' }

    stages {
        stage('Verify Agent') {
            steps {
                sh 'whoami'
                sh 'hostname'
            }
        }

        stage('Verify Docker') {
            steps {
                sh 'docker version'
                sh 'docker ps'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t my-web:v2 .'
            }
        }

        stage('Verify Image') {
            steps {
                sh 'docker images | grep my-web'
            }
        }
    }
}
