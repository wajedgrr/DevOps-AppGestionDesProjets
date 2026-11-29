// Pipeline : build Maven -> build image Docker -> push Docker Hub
// Prérequis Jenkins :
//   1. sudo usermod -aG docker jenkins && sudo systemctl restart jenkins
//   2. Credentials > Global > "Username with password"
//        ID = dockerhub-credentials
//        Username = ton pseudo Docker Hub, Password = un Access Token Docker Hub
pipeline {
    agent any

    environment {
        DOCKERHUB_USER = 'wajedguermessi'                       // <-- à remplacer
        IMAGE_NAME     = "${DOCKERHUB_USER}/gestion-projets-backend"
        IMAGE_TAG      = "${BUILD_NUMBER}"
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/<ton-compte>/<ton-depot>.git'   // <-- à remplacer
            }
        }

        stage('Build Maven (livrable)') {
            steps {
                dir('backend') {
                    sh 'mvn clean package -DskipTests'
                }
            }
        }

        stage('Tests unitaires') {
            steps {
                dir('backend') {
                    sh 'mvn test || true'
                }
            }
        }

        stage('Build image Docker') {
            steps {
                dir('backend') {
                    sh "docker build -t ${IMAGE_NAME}:${IMAGE_TAG} -t ${IMAGE_NAME}:latest ."
                }
            }
        }

        stage('Push Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-credentials',
                                                  usernameVariable: 'DH_USER',
                                                  passwordVariable: 'DH_PASS')]) {
                    sh '''
                        echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin
                        docker push ${IMAGE_NAME}:${IMAGE_TAG}
                        docker push ${IMAGE_NAME}:latest
                    '''
                }
            }
        }

        stage('Déploiement (docker compose)') {
            steps {
                sh '''
                    export DOCKERHUB_USER=${DOCKERHUB_USER}
                    docker compose down || true
                    docker compose up -d
                    docker ps
                '''
            }
        }
    }

    post {
        always {
            sh 'docker logout || true'
            sh "docker rmi ${IMAGE_NAME}:${IMAGE_TAG} || true"   // garde :latest pour compose
        }
        success { echo 'Image construite et poussée sur Docker Hub avec succès' }
        failure { echo 'Le pipeline a échoué, voir les logs' }
    }
}
