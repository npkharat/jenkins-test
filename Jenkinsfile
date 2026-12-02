
pipeline {
    agent {
        docker {
            image 'ubuntu:24.04'
        }
    }

    stages {
        stage('Hello World') {
            steps {
                sh '''
                    echo "Hello World"

                    echo "Ubuntu Version:"
                    cat /etc/os-release

                    echo "OS Release:"
                    cat /etc/lsb-release || true
                '''
            }
        }
    }
}
