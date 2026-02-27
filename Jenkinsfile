pipeline {

    agent { label 'docker-agent' }

    stages {

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t devops-node-app .'
            }
        }

    }

}