
pipeline {
    agent none

    stages {

        stage('Build - Ubuntu') {
            agent {
                docker {
                    image 'ubuntu:24.04'
                }
            }

            steps {
                sh '''
                    mkdir -p output
                    echo "Application Build Artifact" > output/app.txt
                    echo "Build Successful" > output/build.txt
                '''

                stash name: 'build-files',
                      includes: 'output/**'
            }
        }

        stage('Test - Alpine') {
            agent {
                docker {
                    image 'alpine:3.21'
                }
            }

            steps {
                unstash 'build-files'

                sh '''
                    echo "Testing in Alpine container"

                    cat output/app.txt
                    cat output/build.txt

                    test -f output/app.txt

                    echo "Testing successful"
                '''
            }
        }

        stage('Archive') {
            agent {
                docker {
                    image 'ubuntu:24.04'
                }
            }

            steps {
                unstash 'build-files'

                archiveArtifacts artifacts: 'output/*'
            }
        }
    }
}
