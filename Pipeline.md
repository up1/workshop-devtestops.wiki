```
pipeline {
    agent any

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
        stage('Test') {
            steps {
                echo 'Hello World'
            }
        }
        stage('Deploy') {
            steps {
                echo 'Hello World'
            }
        }
    }
}

```