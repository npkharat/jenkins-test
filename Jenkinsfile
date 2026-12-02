pipeline {
    agent any

    parameters {
        choice(name: 'ENV', choices: ['dev', 'staging', 'prod'], description: 'Target environment')
        booleanParam(name: 'RUN_TESTS', defaultValue: true, description: 'Run test suite?')
    }

    stages {
        stage('Test') {
            when { expression { params.RUN_TESTS } }
            steps { sh 'echo "Testing..."' }
        }

        stage('Deploy') {
            when { expression { params.ENV == 'prod' } }
            steps {
                echo "Deploying to PRODUCTION — requires approval in real life."
            }
        }
    }
}