pipeline {
    agent any

    environment {
        VARCEL_TOKEN = credentials('vercel-token')
    }

    stages {
        stage('install') {
            steps {
                bat 'npm install'
            }  
        }
        stage('test') {
            steps {
                echo 'skipping tests -no test scripts found'
            }
        }
        stage('build') {
            steps {
                bat 'npm run build'
            }
        }
        stage('deploy') {
            steps {
                bat 'npx vercel --prod --yes --token %VARCEL_TOKEN%'
            }
        }
        
    }
}