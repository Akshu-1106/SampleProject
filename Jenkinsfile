pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Building Project...'
                bat '"C:\\Users\\aksha\\AppData\\Local\\Programs\\Python\\Python314\\python.exe" hello.py'
            }
        }

        stage('Test') {
            steps {
                echo 'Running Tests...'
                bat '"C:\\Users\\aksha\\AppData\\Local\\Programs\\Python\\Python314\\python.exe" test.py'
            }
        }

        stage('Archive') {
            steps {
                archiveArtifacts artifacts: '*.py', fingerprint: true
            }
        }
    }
}