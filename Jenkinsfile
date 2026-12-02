pipeline {
    agent {
        label 'ubuntu'
    }

    stages {
        stage('Build') {
            steps {
                sh 'echo "Hello World"'
                sh 'cat /etc/os-release'
            }
        }
    }
}