pipeline {
    agent any
    environment {
        PATH = "/opt/homebrew/bin:${env.PATH}"
    }
    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/hassan-jamali/8.2CDevSecOps.git'
            }
        }
        stage('Install Dependencies') {
            steps {
                sh 'npm install'
            }
        }
        stage('Run Tests') {
            environment {
                HOME = "${env.WORKSPACE}"
                SNYK_TOKEN = credentials('SNYK_TOKEN')
            }
            steps {
                sh 'npm test || true'
            }
        }
        stage('Generate Coverage Report') {
            steps {
                sh 'npm run coverage || true'
            }
        }
        stage('NPM Audit (Security Scan)') {
            steps {
                sh 'npm audit || true'
            }
        }
        stage('SonarCloud Analysis') {
            environment {
                // This pulls the token you saved in Jenkins Credentials
                SONAR_TOKEN = credentials('SONAR_TOKEN') 
            }
            steps {
                sh '''
                curl -sSLo sonar-scanner.zip https://binaries.sonarsource.com/Distribution/sonar-scanner-cli/sonar-scanner-cli-5.0.1.3006-macosx.zip
                
                unzip -q -o sonar-scanner.zip
                
                ./sonar-scanner-5.0.1.3006-macosx/bin/sonar-scanner
                '''
            }
        }
    }
}