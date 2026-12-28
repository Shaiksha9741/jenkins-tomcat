pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                git branch: 'master',
                url: 'https://github.com/Shaiksha9741/jenkins-tomcat.git'
            }
        }

        stage('Build') {
            steps { dir('javaapp-standalone'){
                sh 'mvn clean package'
            }
            }
        }
        
        stage('Unit Testing') {
            steps { dir('javaapp-standalone'){
                sh 'mvn test'
            }
            }
        }


        stage('Deploy') {
            steps {
                sh '''
                  cd /var/lib/jenkins/workspace/assign-Q2/javaapp-standalone/target
                  ls -lh
                  java -jar java-sample-21-1.0.0-shaded.jar
                '''
            }
        }
    }
}
