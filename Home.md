Welcome to the demo-devtestops-20250901 wiki!

```
pipeline {
    agent any

    stages {
        stage('Code') {
            steps {
                echo 'Hello World'
            }
        }
        stage('Build') {
            steps {
                echo 'Hello World'
            }
        }
        stage('Scan code') {
            steps {
                echo 'Hello World'
            }
        }
        stage('Unit test') {
            steps {
                echo 'Hello World'
            }
        }
        stage('Deploy') {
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