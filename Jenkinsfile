pipeline {
    agent any

    stages {

        stage('Build Backend') {
            steps {
                dir('backend') {
                    sh 'chmod +x mvnw'
                    sh './mvnw clean package -DskipTests'
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t appgestion-backend:1.0 ./backend'
            }
        }

        stage('Deploy Backend') {
            steps {
                withCredentials([string(credentialsId: 'mysql-root-password', variable: 'MYSQL_ROOT_PASSWORD')]) {
                    sh '''
                        docker rm -f appgestion-container || true

                        docker run -d \
                          --name appgestion-container \
                          --network app-network \
                          -p 8081:8080 \
                          -e DB_URL="jdbc:mysql://mysql-container:3306/test_db?createDatabaseIfNotExist=true" \
                          -e DB_USERNAME="root" \
                          -e DB_PASSWORD="$MYSQL_ROOT_PASSWORD" \
                          appgestion-backend:1.0
                    '''
                }
            }
        }
    }
}
