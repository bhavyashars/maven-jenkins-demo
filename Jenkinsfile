pipeline {
    agent any

    tools {
        maven 'Maven'
    }

    stages {

        stage('Build') {
            steps {
                bat 'cd maven-jenkins-demo && mvn clean compile'
            }
        }

        stage('Test') {
            steps {
                bat 'cd maven-jenkins-demo && mvn test'
            }
        }

        stage('Package') {
            steps {
                bat 'cd maven-jenkins-demo && mvn package'
            }
        }
    }
}
