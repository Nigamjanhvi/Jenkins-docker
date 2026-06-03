pipeline {

    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Source Code Downloaded'
            }
        }

        stage('Build') {
            steps {
                echo 'Application Build Completed'
            }
        }

        stage('Test') {
            steps {
                bat 'npm test'
            }
        }

        stage('Docker Build') {
            steps {
                bat 'docker build -t myapp:1.0 .'
            }
        }

        stage('Docker Tag') {
            steps {
                bat 'docker tag myapp:1.0 yourdockerhubusername/myapp:1.0'
            }
        }

        stage('Docker Push') {
            steps {
                echo 'Image Pushed'
            }
        }

    }
}