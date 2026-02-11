pipeline {
    agent any

    stages {

        stage("Checkout Code") {
            steps {
                checkout scm
            }
        }

        stage("Compile Project") {
            steps {
                sh "mvn clean compile"
            }
        }

        stage("Run App") {
            steps {
                sh "java -cp target/classes com.example.App"
            }
        }
    }
}
