
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'GitHub source code is available'
                sh 'git --version'
            }
        }

        stage('Build') {
            steps {
                echo 'Application build started'
                sh 'mkdir -p build'
                sh 'echo "Build successful" > build/output.txt'
                sh 'cat build/output.txt'
            }
        }

        stage('Test') {
            steps {
                echo 'Executing application tests'
                sh 'test -f build/output.txt'
                echo 'All tests passed'
            }
        }

        stage('Deployment') {
            steps {
                echo 'Deployment simulation successful'
            }
        }
    }

    post {
        success {
            echo 'CI/CD PIPELINE SUCCESS'
        }

        failure {
            echo 'CI/CD PIPELINE FAILED'
        }

        always {
            echo 'Pipeline execution finished'
        }
    }
}
