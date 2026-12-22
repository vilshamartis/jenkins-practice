
pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Checking Python application...'
                bat 'python --version'
                bat 'python -m py_compile app.py'
            }
        }

        stage('Test') {
            steps {
                echo 'Running Python tests...'
                bat 'python test_app.py'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deployment simulation completed!'
            }
        }
    }
}
