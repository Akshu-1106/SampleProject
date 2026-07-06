pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Building Project...'
                bat 'python hello.py'
            }
        }

        stage('Test') {
            steps {
                echo 'Running Tests...'
                bat 'python test.py'
            }
        }

        stage('Archive') {
            steps {
                archiveArtifacts artifacts: '*.py', fingerprint: true
            }
        }
    }
}