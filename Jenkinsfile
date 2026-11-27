pipeline {
    agent any

    options {
        // Mantiene solo las últimas 10 ejecuciones para ahorrar espacio en disco
        buildDiscarder(logRotator(numToKeepStr: '10'))
        // Cancela el pipeline si tarda más de 15 minutos
        timeout(time: 15, unit: 'MINUTES')
        // Añade marcas de tiempo en la salida de consola
        timestamps()
    }

    environment {
        // Permite ejecutar Maven Wrapper si existe, o Maven global en su defecto
        MVN_CMD = "${fileExists('mvnw') ? './mvnw' : 'mvn'}"
    }

    stages {
        stage('1. Checkout') {
            steps {
                echo 'Descargando el código fuente desde GitHub...'
                checkout scm
            }
        }

        stage('2. Entorno y Dependencias') {
            steps {
                echo 'Verificando versiones de Java y Maven...'
                sh '''
                    java -version
                    chmod +x mvnw 2>/dev/null || true
                    ${MVN_CMD} --version
                '''
            }
        }

        stage('3. Compilación') {
            steps {
                echo 'Limpiando y compilando el código fuente...'
                sh '${MVN_CMD} clean compile -B'
            }
        }

        stage('4. Tests Unitarios') {
            steps {
                echo 'Ejecutando batería de pruebas...'
                sh '${MVN_CMD} test -B'
            }
            post {
                always {
                    // Publica los resultados de JUnit en la interfaz de Jenkins aunque falle algún test
                    junit allowEmptyResults: true, testResults: '**/target/surefire-reports/*.xml'
                }
            }
        }

        stage('5. Empaquetado (JAR)') {
            steps {
                echo 'Generando el artefacto ejecutable...'
                // -DskipTests evita volver a ejecutar los tests ya validados en la fase anterior
                sh '${MVN_CMD} package -DskipTests -B'
            }
            post {
                success {
                    // Guarda el .jar generado como artefacto descargable en Jenkins
                    archiveArtifacts artifacts: 'target/*.jar', fingerprint: true, allowEmptyArchive: true
                }
            }
        }

        stage('6. Verificación de Ejecución') {
            steps {
                echo 'Comprobando la integridad del paquete generado...'
                sh '''
                    JAR_FILE=$(ls target/*.jar | grep -v "original" | head -n 1)
                    echo "Artefacto encontrado: ${JAR_FILE}"
                    ls -lh "${JAR_FILE}"
                '''
            }
        }
    }

    post {
        success {
            echo 'Pipeline completado con éxito. El código compila, pasa los tests y el JAR está listo.'
        }
        failure {
            echo 'El pipeline ha fallado. Revisa los logs de la fase marcada en rojo.'
        }
        always {
            // Limpia archivos temporales del workspace tras finalizar
            cleanWs(deleteDirs: true, notFailBuild: true)
        }
    }
}
