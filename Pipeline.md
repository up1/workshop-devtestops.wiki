```
pipeline {
    agent {
        label 'docker01'
    }

    stages {
        stage('Detect changes') {
            steps {
                git branch: 'main', url: 'https://github.com/up1/workshop-devtestops.git' 
            }
        }
        stage('Build') {
            steps {
                sh 'docker compose build dotnet-api'
            }
        }
        stage('Run') {
            steps {
                sh 'docker compose up -d dotnet-api'
            }
        }
        stage('Test') {
            steps {
                sh 'docker compose up dotnet-api-test --abort-on-container-exit'
            }
        }
    }

    post {
        always {
            sh 'docker compose down'
            junit 'postman/reports/results-dotnet.xml'
        }
    }
}

```