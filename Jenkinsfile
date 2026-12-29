
pipeline {
    agent any

    stages {

        stage('Build') {
            steps {
                echo 'Build the application...'
            }
        }

        stage('Test') {
            steps {
                echo 'Test the application...'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying the application...'
            }
        }

    }

    post {
        success {
            echo 'Pipeline executed successfully!'
        }

        failure {
            echo 'Pipeline failed!'
        }
    }
}

