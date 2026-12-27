pipeline {
    agent any

    stages {
        stage('docker build') {
            steps {
                dir ('my-app') {
                    sh 'docker build -t my-image:latest .'
                }
            }
        }
    }
}
