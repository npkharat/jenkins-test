
pipeline {
    agent {
        docker {
            image 'ubuntu:24.04'
        }
    }

    stages {

        stage('Check Environment') {
            steps {
                sh '''
                    echo "Running inside Ubuntu Docker agent"
                    cat /etc/os-release
                    hostname
                    pwd
                '''
            }
        }

        stage('Create Files') {
            steps {
                sh '''
                    mkdir -p output

                    echo "Hello from Jenkins Docker Agent" > output/app.txt

                    echo "Build completed successfully" > output/build-info.txt

                    ls -l output/
                '''
            }
        }

        stage('Test Files') {
            steps {
                sh '''
                    echo "Testing generated files"

                    test -f output/app.txt
                    test -f output/build-info.txt

                    cat output/app.txt

                    echo "All tests passed"
                '''
            }
        }

        stage('Archive Artifacts') {
            steps {
                archiveArtifacts artifacts: 'output/*',
                                 fingerprint: true
            }
        }
    }
}
