```
pipeline {
    agent any

    stages {
        stage('Detect change') {
            steps {
                echo 'Hello World'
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