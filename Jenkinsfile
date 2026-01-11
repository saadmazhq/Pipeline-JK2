pipeline {
    agent any
    environment {
        IMAGE_NAME = "Environment Variable Test"
    }
    stages {
        stage('build') {
            steps {
                echo "${IMAGE_NAME}"
            }
        }
        stage('test') {
            steps {
                echo 'Hello World'
            }    
        }
    }
}
