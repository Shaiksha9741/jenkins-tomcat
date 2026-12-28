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
            steps { dir('javaapp-standalone'){
                sh 'mvn test'
            }
            }
        }

        stage('Build') {
            steps { dir('javaapp-standalone'){
                sh 'mvn clean package'
            }
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                  cd /var/lib/jenkins/workspace/assign-Q2/target
                  java -jar *.jar
                '''
            }
        }
    }
}
