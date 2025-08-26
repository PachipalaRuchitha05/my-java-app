pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Running Maven build...'
                bat 'mvn clean compile' // Use 'sh' instead of 'bat' on Linux/Mac
            }
        }

        stage('Test') {
            steps {
                echo 'Running tests...'
                bat 'mvn test'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Simulated deployment step...'
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }
        failure {
            echo 'Pipeline failed!'
        }
    }
}
