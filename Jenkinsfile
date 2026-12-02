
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

    }
}
