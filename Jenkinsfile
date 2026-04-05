pipeline {
    agent any 
    tools {
        nodejs 'node18'
    }
    stages {
        stage('SCM') {
            steps{
                git branch: 'master', url: 'https://github.com/SteffiJohnson/Jenkins-project3.git'    
                }
        }
        stage('npm install') {
            steps {
                sh 'npm install'
            }
        }
        stage('ng build') {
            steps {
                sh 'npx ng build'
            }
            post {
                success {
                    fingerprint 'dist/keyshell'
                }
            }
        }
        stage('deploy to apache2') {
            steps{
                sh 'cp -rv dist/keyshell/* /var/www/html/'
            }
        }
        stage('archive artifacts'){
            steps{
                sh '''
                    zip -r archive.zip dist/keyshell/*
                '''
                archiveArtifacts artifacts: 'archive.zip', fingerprint: true, onlyIfSuccessful: true
            }
        }
    }
}