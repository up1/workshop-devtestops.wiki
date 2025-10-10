```
pipeline {
    agent {
        label 'docker01'
    }


    stages {
        stage('Detect change') {
            steps {
                git branch: 'main', url: 'https://github.com/up1/workshop-devtestops.git'
            }
        }
        stage('Build and deploy') {
            steps {
                echo 'Hello World'
            }
        }
        stage('API testing') {
            steps {
                sh '''docker compose down
                docker compose up python-api-test --abort-on-container-exit'''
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