```
pipeline {
    agent any

    stages {
        stage('Code change') {
            steps {
                git branch: 'main', url: 'https://github.com/up1/workshop-devtestops.git'
            }
        }
        stage('Build') {
            steps {
                echo 'Hello World'
            }
        }
        stage('Run') {
            steps {
                echo 'Hello World'
            }
        }
        stage('Test') {
            steps {
                echo 'Hello World'
            }
        }
    }
}

```