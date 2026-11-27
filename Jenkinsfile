pipeline {
    agent any

        stages {
 
            stage ('Primera Fase: Ejecutar tests') {
                steps {
                    sh "mvn clean compile test"
                }
            }

            stage ('Segunda Fase: Compilación de la aplicación') {
                steps {
                    sh "mvn -f pom.xml clean install -Dmaven.test.skip=true"   
                }
            }
  
            stage ('Tercera Fase: CrearCreate docker image') {
                steps {
                 echo "creando docker"
                }

            }
        }
}
