pipeline {
    agent any

    stages {

        stage('Git Checkout') {
            steps {
                git branch: 'main',
                url: 'https://github.com/USERNAME/mlops-demo.git'
            }
        }

        stage('Build') {
            steps {
                bat 'python app.py'
            }
        }

        stage('Docker Build') {
            steps {
                bat 'docker build -t python-app .'
            }
        }

        stage('Docker Run') {
            steps {
                bat 'docker run python-app'
            }
        }

    }
}
