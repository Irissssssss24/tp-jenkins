pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                echo 'Build réussi'
            }
        }
        stage('Test') {
            steps {
                echo 'Lancement du test qui va échouer...'
                echo 'Tests réussis !'
            }
        }
        stage('Deploy') {
            steps {
                echo 'Déploiement terminé'
            }
        }
    }
}
