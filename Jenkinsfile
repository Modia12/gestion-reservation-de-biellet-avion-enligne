pipeline {
    agent any

    environment {
        IMAGE_NAME = "gestion-billet-avion"
        REGISTRY = "docker.io/tonutilisateur"
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/toncompte/gestion-reservation-de-biellet-avion-enligne.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    docker.build("${IMAGE_NAME}:latest")
                }
            }
        }

        stage('Run Tests') {
            steps {
                sh 'npm test'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([string(credentialsId: 'dockerhub-token', variable: 'DOCKERHUB_TOKEN')]) {
                    sh """
                    echo $DOCKERHUB_TOKEN | docker login -u tonutilisateur --password-stdin
                    docker push ${REGISTRY}/${IMAGE_NAME}:latest
                    """
                }
            }
        }

        stage('Deploy') {
            steps {
                echo 'Déploiement sur le serveur...'
                // Par exemple : sh 'ssh user@serveur docker pull ... && docker run ...'
            }
        }
    }
}
