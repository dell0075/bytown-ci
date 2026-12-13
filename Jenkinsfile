pipeline {
    agent any

    environment {
        SEED = '11'
    }

    stages {
        stage('Test seed 11') {
            steps {
                sh 'pytest'
            }
        }
    }

    post {
        always {
            echo 'Test run complete'
        }
    }
}
