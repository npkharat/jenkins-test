pipeline {
    agent {
        label 'ubuntu'
    }

    stages {
        stage('Hello World') {
            steps {
                sh '''
                    echo "Hello World"

                    echo "Ubuntu Version:"
                    cat /etc/os-release
                '''
            }
        }
    }
}