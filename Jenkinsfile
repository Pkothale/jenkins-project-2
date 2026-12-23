
pipeline {
    agent any

    options {
        skipDefaultCheckout()
    }

    environment {
        DEPLOY_DIR = '/opt/devops-app'
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Pkothale/jenkins-project-2.git'
            }
        }

        stage('Compile') {
            steps {
                echo 'Compiling Java source code'
                sh 'mvn clean compile'
            }
        }

        stage('Test') {
            steps {
                echo 'Running unit tests'
                sh 'mvn test'
            }
            post {
                always {
                    junit 'target/surefire-reports/*.xml'
                }
            }
        }

        stage('Package') {
            steps {
                echo 'Generating JAR file'
                sh 'mvn package -DskipTests'
            }
        }

        stage('Archive Artifact') {
            steps {
                archiveArtifacts artifacts: 'target/*.jar',
                                 fingerprint: true
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying Java application'
                sh 'cp target/devops-app-1.0.0.jar $DEPLOY_DIR/'
            }
        }

        stage('Verify') {
            steps {
                sh 'java -jar $DEPLOY_DIR/devops-app-1.0.0.jar'
            }
        }
    }

    post {
        success {
            echo 'Application deployed successfully'
        }

        failure {
            echo 'Pipeline failed'
        }

        always {
            echo 'Pipeline execution completed'
        }
    }
}

