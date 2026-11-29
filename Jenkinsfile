pipeline {
    agent any

    tools {
        maven 'Maven3'
        jdk   'JDK17'
    }

    environment {
        GIT_URL  = 'https://github.com/wajedgrr/DevOps-AppGestionDesProjets.git'
        BACK_DIR = 'backend'
        EMAIL_TO = 'wajedguermessi58@gmail.com'
    }

    triggers {
        githubPush()                 // webhook GitHub
        pollSCM('H/2 * * * *')       // secours : vérifie GitHub toutes les 2 min
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: "${GIT_URL}", credentialsId: 'github-credentials'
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

        stage('Package') {
            steps {
                dir("${BACK_DIR}") { sh 'mvn -B package -DskipTests' }
            }
            post {
                success { archiveArtifacts artifacts: "${BACK_DIR}/target/*.jar", allowEmptyArchive: true }
            }
        }
    }

    post {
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
