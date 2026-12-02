
pipeline {
    agent {
        label 'node21'
    }

    stages {
        stage('Check Environment') {
            steps {
                sh '''
                    echo "Checking Node.js environment"
                    node --version
                    npm --version
                    java -version
                '''
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'npm install'
            }
        }

        stage('Build') {
            steps {
                sh 'npm run build'
            }
        }

        stage('Test') {
            steps {
                sh 'npm test'
            }
        }
    }

    post {
        success {
            echo 'Node.js pipeline completed successfully!!!!!!!!!!!!!!!1'
        }
        failure {
            echo 'Node.js pipeline failed!!!!!!!!!'
        }
    }
}
