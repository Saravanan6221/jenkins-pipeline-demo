pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo "Checking out source code..."
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo "Building Application..."
                sh 'echo Build Successful'
            }
        }

        stage('Test') {
            steps {
                echo "Running Test..."
                sh 'echo All Tests Passed'
            }
        }

        stage('Deploy') {
            steps {
                echo "Application deployed successfully."
            }
        }
    }

    post {
        success {
            echo "Pipeline Completed Successfully."
        }

        failure {
            echo "Pipeline Failed."
        }
    }
}
