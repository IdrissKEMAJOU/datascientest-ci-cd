pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Construction du projet...'
                sh 'echo "Build OK"'
            }
        }
        stage('Test') {
            steps {
                echo 'Lancement des tests...'
                sh 'echo "Tests OK"'
            }
        }
        stage('Deploy') {
            steps {
                echo 'Déploiement...'
                sh 'echo "Deploy OK"'
            }
        }
    }
}
