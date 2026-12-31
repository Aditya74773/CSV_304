pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Main branch validation') {
            when {
                branch 'main'
            }
            steps {
                echo 'Hi from m jenkins'
            }
        }

        stage('Release') {
            when {
                branch 'main'
            }
            steps {
                echo 'Ahello frrom jenkins'
            }
        }

        stage('Feature branch checks') {
            when {
                not {
                    branch 'main'
                }
            }
            steps {
                echo "Running feature branch checks for ${env.BRANCH_NAME}"
                echo 'Running feature branch checks for ${env.BRANCH_NAME}'
            }
        }
    }
}


