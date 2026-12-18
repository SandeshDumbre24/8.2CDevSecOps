// SIT223 8.2C DevSecOps pipeline (Jenkins on Windows, so `bat` instead of `sh`).
// Part 1 Task 2: Checkout, Install, Test, Coverage, NPM Audit
// Part 2 Task 1: SonarCloud Analysis
pipeline {
    agent any

    tools {
        // Managed by the NodeJS plugin: Manage Jenkins > Tools > NodeJS installations
        nodejs 'node18'
    }

    triggers {
        // Checks GitHub every 2 minutes and builds when there is a new commit
        pollSCM('H/2 * * * *')
    }

    environment {
        SCANNER_VERSION = '7.2.0.5079'
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/SandeshDumbre24/8.2CDevSecOps.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                bat 'npm install'
            }
        }

        stage('Run Tests') {
            steps {
                bat 'npm test || exit /b 0'
            }
        }

        stage('Generate Coverage Report') {
            steps {
                bat 'npm run coverage || exit /b 0'
            }
        }

        stage('NPM Audit (Security Scan)') {
            steps {
                bat 'npm audit || exit /b 0'
            }
        }

        stage('SonarCloud Analysis') {
            steps {
                withCredentials([string(credentialsId: 'SONAR_TOKEN', variable: 'SONAR_TOKEN')]) {
                    bat '''
                        if not exist sonar-scanner-%SCANNER_VERSION%-windows-x64 (
                            powershell -NoProfile -Command "Invoke-WebRequest -UseBasicParsing -Uri https://binaries.sonarsource.com/Distribution/sonar-scanner-cli/sonar-scanner-cli-%SCANNER_VERSION%-windows-x64.zip -OutFile sonar-scanner.zip"
                            powershell -NoProfile -Command "Expand-Archive -Force sonar-scanner.zip ."
                        )
                        sonar-scanner-%SCANNER_VERSION%-windows-x64\\bin\\sonar-scanner.bat -Dsonar.token=%SONAR_TOKEN%
                    '''
                }
            }
        }
    }
}
