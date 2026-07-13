pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Source code is available'
            }
        }

        stage('Compile Java') {
            steps {
                sh 'javac Main.java'
            }
        }

        stage('Run Java Program') {
            steps {
                sh 'java Main'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t java-app .'
            }
        }

        stage('Run Docker Container') {
            steps {
                sh 'docker run --rm java-app'
            }
        }

    }
}
