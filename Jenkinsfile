pipeline {
    agent any

    tools {
        // Debe coincidir exactamente con el nombre configurado en Manage Jenkins > Tools
        maven 'Maven3'
    }

    options {
        buildDiscarder(logRotator(numToKeepStr: '10'))
        timeout(time: 15, unit: 'MINUTES')
        timestamps()
    }

    stages {
        stage('1. Entorno') {
            steps {
                sh '''
                    java -version
                    mvn --version
                '''
            }
        }

        stage('2. Compilación') {
            steps {
                sh 'mvn clean compile -B'
            }
        }

        stage('3. Tests Unitarios') {
            steps {
                sh 'mvn test -B'
            }
            post {
                always {
                    junit allowEmptyResults: true, testResults: '**/target/surefire-reports/*.xml'
                }
            }
        }

        stage('4. Empaquetado (JAR)') {
            steps {
                sh 'mvn package -DskipTests -B'
            }
            post {
                success {
                    archiveArtifacts artifacts: 'target/*.jar', fingerprint: true, allowEmptyArchive: true
                }
            }
        }
    }

    post {
        always {
            cleanWs(deleteDirs: true, notFailBuild: true)
        }
    }
}
