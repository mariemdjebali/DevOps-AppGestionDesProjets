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
        stage('SonarQube Analysis') {
            steps {
                dir('backend') {
                    withSonarQubeEnv('SonarQube') {
                        sh './mvnw org.sonarsource.scanner.maven:sonar-maven-plugin:sonar -Dsonar.projectKey=DevOps-AppGestionDesProjets'
                    }
                }
            }
        }
        stage('Build Docker Image') {
            steps {
                sh 'docker build -t appgestion-backend:1.0 ./backend'
            }
        }
        stage('Publish Docker Image') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-credentials', usernameVariable: 'DOCKERHUB_USERNAME', passwordVariable: 'DOCKERHUB_TOKEN')]) {
                    sh '''
                        printf '%s' "$DOCKERHUB_TOKEN" | docker login -u "$DOCKERHUB_USERNAME" --password-stdin
                        docker tag appgestion-backend:1.0 "$DOCKERHUB_USERNAME/appgestion-backend:1.0"
                        docker push "$DOCKERHUB_USERNAME/appgestion-backend:1.0"
                        docker logout
                    '''
                }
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
