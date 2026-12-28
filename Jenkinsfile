pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                git branch: 'master',
                url: 'https://github.com/Shaiksha9741/jenkins-tomcat.git'
            }
        }

        stage('Unit Testing') {
            steps {
                sh 'mvn clean test'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                  sudo cp target/artisantek-app.war /opt/tomcat/webapps/
                  sudo systemctl restart tomcat
                '''
            }
        }
    }
}
