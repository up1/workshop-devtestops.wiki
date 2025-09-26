```
pipeline {
    agent {
        label 'node01'
    }


    stages {
        stage('Code change') {
            steps {
                git branch: 'main', url: 'https://github.com/up1/workshop-devtestops.git'
            }
        }
        stage('Build') {
            steps {
                sh '''
                docker compose down
                docker compose build python-api
                '''
            }
        }
        stage('Run') {
            steps {
                sh 'docker compose up -d python-api'
            }
        }
        stage('Test') {
            steps {
                sh 'docker compose run python-api-test'
            }
        }
    }
}

```