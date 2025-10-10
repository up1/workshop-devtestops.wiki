```
pipeline {
    agent any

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
                echo 'Hello World'
            }
        }
    }
}


```