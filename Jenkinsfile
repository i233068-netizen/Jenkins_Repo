pipeline {
    agent any

    tools {
        maven 'Maven'   // The Maven tool name from Jenkins Global Tool Configuration
    }

    parameters {
        string(name: 'BRANCH_NAME', defaultValue: 'main', description: 'Branch to build')
        string(name: 'BUILD_ENV', defaultValue: 'dev', description: 'Build environment (dev, qa, prod)')
    }

    environment {
        NEW_VERSION = "1.3.0"
    }

    stages {
        stage('Build') {
            steps {
                echo "Building version ${NEW_VERSION} on branch ${params.BRANCH_NAME}"
                // On Linux we use 'sh' instead of 'bat'
                sh "mvn clean package -Dversion=${NEW_VERSION}"
            }
        }

        stage('Unit Test') {
            when {
                expression { return params.BUILD_ENV == 'dev' }
            }
            steps {
                echo 'Running unit tests...'
                sh "mvn test"
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying application...'
                // Add your real deploy commands here (scp, docker push, etc.)
            }
        }
    }

    post {
        always {
            echo 'Cleaning up workspace...'
            // Uncomment the next line if you want to delete the workspace after every build
            // deleteDir()
        }
        success {
            echo 'Pipeline succeeded.'
        }
        failure {
            echo 'Pipeline failed.'
        }
    }
}
