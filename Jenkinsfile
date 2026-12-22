pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Checking Python application...'
                sh 'python3 --version'
                sh 'python3 -m py_compile app.py'
            }
        }

        stage('Test') {
            steps {
                echo 'Running Python tests...'
                sh 'python3 test_app.py'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deployment simulation completed!'
            }
        }
    }
}
