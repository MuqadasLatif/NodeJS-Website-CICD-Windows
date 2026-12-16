pipeline {

    agent any

    tools {
        nodejs "NodeJS-24"
    }

    stages {

        stage('Checkout Code') {
            steps {
                git branch: 'main',
                url: 'https://github.com/MuqadasLatif/NodeJS-Website-CICD-Windows.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                bat 'npm install'
            }
        }

        stage('Deploy Files') {
            steps {
                bat '''
                xcopy "%WORKSPACE%\\*" "C:\\inetpub\\wwwroot\\NodeJS-Website-CICD-Windows\\" /E /I /Y
                '''
            }
        }

        stage('Restart Application') {
            steps {
                bat '''
                set "PATH=%PATH%;C:\\Users\\dell\\AppData\\Roaming\\npm"
                pm2 restart NodeJS-Website-Portfolio
                '''
            }
        }

    }
}
