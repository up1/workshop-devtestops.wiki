```
pipeline {
    agent any

    stages {
        stage('Check code change') {
            steps {
                git branch: 'main', url: 'https://github.com/up1/workshop-devtestops.git'
            }
        }
        stage('Build python API') {
            steps {
                echo 'Hello World'
            }
        }
        stage('Create container of python API') {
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