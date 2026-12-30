pipeline {

    agent {
        label 'agent-java'
    }

    options {
        skipDefaultCheckout(true)
        timestamps()
    }

    environment {
        APP_NAME = 'task-management'
        APP_VERSION = '1.0.0'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Check Environment') {
            steps {
                sh '''
                    java -version
                    mvn -version
                '''
            }
        }

        stage('Build') {
            steps {
                sh 'mvn -B clean compile'
            }
        }

        stage('Unit Tests') {
            steps {
                sh 'mvn -B test'
            }
        }

        stage('Integration Tests') {
            steps {
                sh 'mvn -B verify -DskipUnitTests'
            }
        }

        stage('Package') {
            steps {
                sh 'mvn -B package -DskipTests'
            }
        }

        stage('Archive') {
            steps {
                archiveArtifacts(
                    artifacts: 'target/*.jar',
                    fingerprint: true
                )
            }
        }

        stage('Docker Build') {
            steps {
                sh '''
                    docker build \
                      -t ${APP_NAME}:${APP_VERSION} .
                '''
            }
        }
    }

    post {
        always {
            junit(
                testResults: 'target/*-reports/*.xml',
                allowEmptyResults: true
            )
        }

        success {
            echo 'Pipeline Spring Boot reussi !'
        }

        failure {
            echo 'Echec du pipeline Spring Boot !'
        }

        cleanup {
            echo 'Fin du traitement.'
        }
    }
}
