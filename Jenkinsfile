pipeline {
    agent any

    stages {

        stage('Build') {
            steps {
                sh 'g++ main.cpp -o app'
            }
        }

        stage('Run') {
            steps {
                sh './app'
            }
        }

    }
}
