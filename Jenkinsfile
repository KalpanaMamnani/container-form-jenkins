pipeline {
    agent any

    environment {
        DOCKER_USERNAME = credentials('docker-username')
        DOCKER_PASSWORD = credentials('docker-password')
        IMAGE_NAME = "${DOCKER_USERNAME}/contactform-app:latest"
    }

    stages {

        stage('Checkout Code') {
            steps {
                git branch: 'main', url: 'https://github.com/KalpanaMamnani/container-form-jenkins.git'
            }
        }

        stage('Docker Login') {
            steps {
                sh """
                echo $DOCKER_PASSWORD | docker login -u $DOCKER_USERNAME --password-stdin
                """
            }
        }

        stage('Build Image') {
            steps {
                sh """
                export APP_IMAGE=$IMAGE_NAME
                docker compose build app
                """
            }
        }

        stage('Push Image') {
            steps {
                sh """
                docker push $IMAGE_NAME
                """
            }
        }
    }
}
