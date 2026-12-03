pipeline {
    agent any

    tools {
        nodejs 'Node22'
    }

    environment {
        IMAGE_NAME   = 'telemedicine-app'
        IMAGE_TAG    = "${env.BUILD_NUMBER}"
        COMPOSE_PROJECT_NAME = "telemedicine-${env.BUILD_NUMBER}"
        DATABASE_URL = 'postgresql://build:build@localhost:5432/build'
    }

    options {
        timestamps()
        disableConcurrentBuilds()
        timeout(time: 30, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '20'))
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Install dependencies') {
            steps {
                sh 'npm ci'
            }
        }

        stage('Lint') {
    steps {
        catchError(buildResult: 'UNSTABLE', stageResult: 'UNSTABLE') {
            sh 'npm run lint'
        }
    }
}

        stage('Typecheck') {
            steps {
                sh 'npm run typecheck'
            }
        }

        stage('Build app') {
            steps {
                sh 'npm run build'
            }
        }

        stage('Docker build') {
            steps {
                sh "docker build --target runner -t ${IMAGE_NAME}:${IMAGE_TAG} ."
            }
        }

        stage('Trivy scan') {
            steps {
                sh "trivy image --no-progress --exit-code 0 --severity HIGH,CRITICAL ${IMAGE_NAME}:${IMAGE_TAG}"
            }
        }

        stage('Smoke test') {
            steps {
                withCredentials([
                    string(credentialsId: 'telemedicine-postgres-password', variable: 'POSTGRES_PASSWORD'),
                    string(credentialsId: 'telemedicine-jwt-secret', variable: 'JWT_SECRET')
                ]) {
                    sh '''
                        set -e
                        trap 'docker compose down -v || true; rm -f .env' EXIT

                        printf 'POSTGRES_USER=postgres\\nPOSTGRES_PASSWORD=%s\\nPOSTGRES_DB=telemedicine\\nJWT_SECRET=%s\\n' "$POSTGRES_PASSWORD" "$JWT_SECRET" > .env

                        docker compose up -d
                        curl --fail --retry 6 --retry-delay 5 --retry-all-errors http://localhost:3000/api/health
                    '''
                }
            }
        }
    }

    post {
        always {
            sh '''
                docker compose down -v || true
                rm -f .env
                docker rmi ${IMAGE_NAME}:${IMAGE_TAG} || true
            '''
            deleteDir()
        }
    }
}
