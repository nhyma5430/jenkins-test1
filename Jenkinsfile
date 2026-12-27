pipeline {
    agent any

    environment {
        IMAGE_NAME = "nhymapakhrin/frontend-demo"
        IMAGE_TAG = "$BUILD_NUMBER"
    }

    stages {

        
        stage('docker build') {
            steps {
                dir('my-app') {
                sh 'docker build -t ${IMAGE_NAME}:${IMAGE_TAG} .'
                }
            }
        }
        stage('docker login+push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub', passwordVariable: 'pswd', usernameVariable: 'uname')]) {
                    sh 'echo ${pswd} | docker login -u ${uname} --password-stdin'
                }
                
                sh 'docker push ${IMAGE_NAME}:${IMAGE_TAG}'
                sh 'docker logout'
            }
        }
    stage('cleaning workspace') {
            steps {
                cleanWs()
            }
        }    
    }
}
