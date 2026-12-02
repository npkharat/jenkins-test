
pipeline {
    agent none

    stages {

        stage('Build') {
            agent {
                label 'ubuntu'
            }

            steps {
                echo 'Running on Ubuntu agent'
                sh 'cat /etc/os-release'
            }
        }

        stage('Test') {
            agent {
                label 'ubuntu'
            }

            steps {
                echo 'Running on Alpine agent'
                sh 'cat /etc/os-release'
            }
        }
    }
}
