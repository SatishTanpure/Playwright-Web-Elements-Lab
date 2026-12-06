
pipeline {
    agent any

    stages {

        // Stage 1: Displays the application name and deployment welcome message.
        stage('Welcome') {
            steps {
                echo 'Welcome to Playwright Web Elements Lab Deployment'
            }
        }

        // Stage 2: Downloads the latest application source code from GitHub.
        stage('Checkout Code') {
            steps {
                echo 'Checking out application source code'

                git branch: 'main',
                    url: 'https://github.com/SatishTanpure/Playwright-Web-Elements-Lab.git'

                echo 'Application source code checkout completed'
            }
        }

        // Stage 3: Verifies that Node.js and NPM are available on the Jenkins agent.
        stage('Environment Dependencies Check') {
            steps {
                echo 'Checking Node.js version'
                bat 'node --version'

                echo 'Checking NPM version'
                bat 'npm --version'
            }
        }

        // Stage 4: Checks the application files before deployment.
        stage('Build Application') {
            steps {
                echo 'Starting application build'

                echo 'Validating application files'
                bat 'dir'

                echo 'Application validation completed'
            }
        }

        // Stage 5: Copies application files from the Jenkins workspace to the deployment directory.
        stage('Deploy Application') {
            steps {
                echo 'Starting application deployment'

                bat '''
                    if not exist "C:\\Jenkins-Deployment\\Playwright-Web-Elements-Lab" mkdir "C:\\Jenkins-Deployment\\Playwright-Web-Elements-Lab"

                    xcopy /E /I /Y "index.html" "C:\\Jenkins-Deployment\\Playwright-Web-Elements-Lab\\"
                    xcopy /E /I /Y "css" "C:\\Jenkins-Deployment\\Playwright-Web-Elements-Lab\\css\\"
                    xcopy /E /I /Y "js" "C:\\Jenkins-Deployment\\Playwright-Web-Elements-Lab\\js\\"
                '''

                echo 'Application deployment completed'
            }
        }

        // Stage 6: Verifies that the application files exist in the deployment directory.
        stage('Post Deployment Validation') {
            steps {
                echo 'Validating deployed application'

                bat 'dir "C:\\Jenkins-Deployment\\Playwright-Web-Elements-Lab"'

                echo 'Post deployment validation completed'
            }
        }
    }

    // Defines messages to execute after the pipeline succeeds, fails, or finishes.
    post {

        // Executes when all pipeline stages complete successfully.
        success {
            echo 'SUCCESS: Application deployment pipeline completed'
        }

        // Executes when a pipeline stage fails and helps identify the failure.
        failure {
            echo 'ERROR: Application deployment pipeline failed'
            echo 'DEBUG: Check Jenkins Console Output'
            echo 'DEBUG: Identify the failed stage'
            echo 'DEBUG: Check the error message'
        }

        // Executes regardless of whether the pipeline succeeds or fails.
        always {
            echo 'Application deployment pipeline execution finished'
        }
    }
}
