```
pipeline {
    agent {
        label 'node01'
    }

    stages {
        stage('Check code change') {
            steps {
                git branch: 'main', url: 'https://github.com/up1/workshop-devtestops.git'
            }
        }
        stage('Build python API') {
            steps {
                sh 'docker compose build python-api'
            }
        }
        stage('Create container of python API') {
            steps {
                sh '''docker compose down
docker compose up -d python-api'''
            }
        }
        stage('API testing') {
            steps {
                sh 'docker compose up python-api-test --abort-on-container-exit'
            }
        }
    }
    post {
        always {
            junit 'postman/reports/*.xml'
        }
    }
}

```