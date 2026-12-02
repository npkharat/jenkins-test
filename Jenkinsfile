pipeline {
    agent any

    environment{
        APP_NAME = 'my-app'
        APP_VERSION = 'v5'
    }

    stages{
        stage('Checkout'){
            steps{
                checkout scm
                sh 'echo "Building branch: $GIT_BRANCH"'
            }
        }
        stage('Build'){
            steps{
                sh 'echo "Building application"'
            }
        }
        stage('Test'){
            steps{
                sh 'echo "Testing application"'
            }
        }
        stage('Archive artifact'){
            steps{
                sh 'echo "archiving artifacts"'
            }
        }
    }

    post {
        always {
            echo "Pipeline finished for ${env.APP_NAME} with version ${env.APP_VERSION}"
        }
        failure {
            echo "Build failed - check console logs!!!"
        }
    }
}