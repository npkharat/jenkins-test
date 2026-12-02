```groovy
pipeline {
    agent {
        label 'ubuntu'
    }

    parameters {
        choice(
            name: 'env',
            choices: ['dev', 'prod'],
            description: 'Target environment'
        )

        booleanParam(
            name: 'RUN_TEST',
            defaultValue: true,
            description: 'Run test stage?'
        )
    }

    stages {
        stage('Build') {
            steps {
                echo "Building app"
            }
        }

        stage('Test') {
            when {
                expression {
                    params.RUN_TEST
                }
            }
            steps {
                echo "Testing"
            }
        }

        stage('Deploy to prod') {
            when {
                expression {
                    params.env == 'prod'
                }
            }
            steps {
                script {
                    timeout(time: 30, unit: 'MINUTES') {
                        input(
                            message: 'Approve prod deployment?',
                            ok: 'Deploy',
                            submitter: 'admin'
                        )
                    }
                }
            }
        }

        stage('Deploy') {
            steps {
                echo "Deploying ${params.env}"
            }
        }
    }

    post {
        success {
            echo "Pipeline finished-----------------"
        }

        failure {
            echo "Build failed.."
        }
    }
}
```