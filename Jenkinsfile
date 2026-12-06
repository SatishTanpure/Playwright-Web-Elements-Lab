
pipeline {
    agent any

    stages {

        stage('Welcome') {
            steps {
                echo 'Welcome to Playwright Web Elements Lab'
            }
        }

        stage('Checkout Code') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/SatishTanpure/Playwright-Web-Elements-Lab.git'
            }
        }
        stage('start testing') {
            steps{
                echo 'Execution Started'
            }
        }
    }
}
