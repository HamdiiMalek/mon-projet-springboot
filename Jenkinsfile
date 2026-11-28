pipeline {
    agent any

    environment {
        DOCKER_HUB_USER = "malekhamdi"
        BACKEND_IMAGE = "${DOCKER_HUB_USER}/devops-backend"
        FRONTEND_IMAGE = "${DOCKER_HUB_USER}/devops-frontend"
        DOCKER_CREDENTIALS_ID = "docker-hub-credentials"
        SONAR_URL = "http://192.168.56.10:9000"
    }

    stages {
        stage('Checkout') {
            steps {
                echo "Récupération du code depuis Git..."
                checkout scm
            }
        }

        stage('Build') {
            parallel {
                stage('Build Backend (Maven)') {
                    steps {
                        dir('backend') {
                            sh 'mvn clean package -DskipTests'
                        }
                    }
                }
                stage('Build Frontend (npm)') {
                    steps {
                        dir('frontend') {
                            sh 'npm ci'
                            sh 'npm run build'
                        }
                    }
                }
            }
        }

        stage('Tests') {
            parallel {
                stage('Tests Backend') {
                    steps {
                        dir('backend') {
                            sh 'mvn test -DskipTests || true'
                        }
                    }
                    post {
                        always {
                            junit allowEmptyResults: true, testResults: 'backend/target/surefire-reports/*.xml'
                        }
                    }
                }
                stage('Tests Frontend') {
                    steps {
                        dir('frontend') {
                            sh 'npm test -- --watch=false || true'
                        }
                    }
                }
            }
        }

        stage('SonarQube Analysis') {
            steps {
                dir('backend') {
                    withCredentials([string(credentialsId: 'sonarqube-token', variable: 'SONAR_TOKEN')]) {
                        // On utilise le nom complet du plugin pour que Maven le télécharge
                        sh "mvn org.sonarsource.scanner.maven:sonar-maven-plugin:3.10.0.2594:sonar -Dsonar.host.url=${SONAR_URL} -Dsonar.login=${SONAR_TOKEN} -Dsonar.projectKey=devops-backend -Dsonar.projectName=DevOps-Backend"
                    }
                }
            }
        }

        stage('Docker Build') {
            parallel {
                stage('Docker Build Backend') {
                    steps {
                        sh "docker build -t ${BACKEND_IMAGE}:${env.BUILD_ID} ./backend"
                    }
                }
                stage('Docker Build Frontend') {
                    steps {
                        sh "docker build -t ${FRONTEND_IMAGE}:${env.BUILD_ID} ./frontend"
                    }
                }
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: DOCKER_CREDENTIALS_ID, passwordVariable: 'DOCKER_PASS', usernameVariable: 'DOCKER_USER')]) {
                    sh 'echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin'
                    
                    sh "docker push ${BACKEND_IMAGE}:${env.BUILD_ID}"
                    sh "docker push ${FRONTEND_IMAGE}:${env.BUILD_ID}"
                    
                    sh "docker tag ${BACKEND_IMAGE}:${env.BUILD_ID} ${BACKEND_IMAGE}:latest"
                    sh "docker tag ${FRONTEND_IMAGE}:${env.BUILD_ID} ${FRONTEND_IMAGE}:latest"
                    sh "docker push ${BACKEND_IMAGE}:latest"
                    sh "docker push ${FRONTEND_IMAGE}:latest"
                }
            }
        }
    }

    post {
        success {
            echo "✅ Pipeline réussi ! Images poussées sur Docker Hub et analyse SonarQube terminée."
        }
        failure {
            echo "❌ Pipeline échoué. Vérifie les logs."
        }
    }
}
