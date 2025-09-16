```
pipeline {
    agent any

    stages {
        stage('Check code change') {
            steps {
                echo 'Hello World'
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