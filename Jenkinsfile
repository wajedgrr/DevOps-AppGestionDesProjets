pipeline {
    agent any

    tools {
        maven 'Maven3'
        jdk   'JDK17'
    }

    environment {
        GIT_URL        = 'https://github.com/wajedgrr/DevOps-AppGestionDesProjets.git'
        BACK_DIR       = 'backend'
        EMAIL_TO       = 'wajedguermessi58@gmail.com'
        DOCKERHUB_USER = 'wajedguermessi'
        IMAGE_NAME     = "${DOCKERHUB_USER}/gestion-projets-backend"
        IMAGE_TAG      = "${BUILD_NUMBER}"
    }

    triggers {
        githubPush()
        pollSCM('H/2 * * * *')
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: "${GIT_URL}"
            }
        }

        stage('Tests unitaires') {
            steps {
                dir("${BACK_DIR}") { sh 'mvn -B clean test' }
            }
            post {
                always { junit allowEmptyResults: true, testResults: "${BACK_DIR}/target/surefire-reports/*.xml" }
            }
        }

        // ===== NOUVEAU : analyse SonarQube =====
        stage('SonarQube') {
            steps {
                dir("${BACK_DIR}") {
                    withSonarQubeEnv('SonarQube') {
                        sh 'mvn -B org.sonarsource.scanner.maven:sonar-maven-plugin:3.11.0.3922:sonar'
                    }
                }
            }
        }

        // ===== NOUVEAU : attente du Quality Gate =====
        stage('Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Package') {
            steps {
                dir("${BACK_DIR}") { sh 'mvn -B package -DskipTests' }
            }
            post {
                success { archiveArtifacts artifacts: "${BACK_DIR}/target/*.jar", allowEmptyArchive: true }
            }
        }

        stage('Build image Docker') {
            steps {
                dir("${BACK_DIR}") {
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
                    docker compose down || true
                    DOCKERHUB_USER=${DOCKERHUB_USER} docker compose up -d
                    docker ps
                '''
            }
        }
    }

    post {
        always {
            sh 'docker logout || true'
            sh "docker rmi ${IMAGE_NAME}:${IMAGE_TAG} || true"
        }
        failure {
            emailext(
                to: "${EMAIL_TO}",
                subject: "ÉCHEC - ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                body: "Le build a échoué. Détails : ${env.BUILD_URL}console",
                attachLog: true
            )
        }
    }
}
