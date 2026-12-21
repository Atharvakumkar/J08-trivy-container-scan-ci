pipeline {
    agent any

    environment {
        IMAGE_TAG = "j08-trivy-scan-ci:${BUILD_NUMBER}"
        CONTAINER_NAME = "j08-test-${BUILD_NUMBER}"
        TRIVY_IMAGE = 'aquasec/trivy:0.77.0'
    }

    stages {
        stage('Checkout') {
            steps {
                sh 'docker --version'
                sh 'ls -la'
            }
        }

        stage('Build Multistage Image') {
            steps {
                sh '''
                    docker build \
                        --target runtime \
                        --build-arg APP_VERSION="$BUILD_NUMBER" \
                        -t "$IMAGE_TAG" .

                    docker images "$IMAGE_TAG"
                '''
            }
        }

        stage('Trivy Vulnerability Scan') {
            steps {
                sh '''
                    echo "Generating Trivy vulnerability report..."

                    docker run --rm \
                        -v /var/run/docker.sock:/var/run/docker.sock \
                        -v trivy-cache-${BUILD_NUMBER}:/root/.cache/
                        "$TRIVY_IMAGE" image \
                        --quiet \
                        --format json \
                        --exit-code 0 \
                        "$IMAGE_TAG" > trivy-report.json

                    echo "Running CRITICAL and HIGH vulnerability security gate..."

                    docker run --rm \
                        -v /var/run/docker.sock:/var/run/docker.sock \
                        -v trivy-cache:/root/.cache/ \
                        "$TRIVY_IMAGE" image \
                        --severity CRITICAL,HIGH \
                        --ignore-unfixed \
                        --exit-code 1 \
                        "$IMAGE_TAG"
                '''
            }
        }

        stage('Smoke Test') {
            steps {
                sh 'docker run -d --name "$CONTAINER_NAME" "$IMAGE_TAG"'
                sh '''
                    sleep 2
                    docker exec "$CONTAINER_NAME" whoami
                    CONTAINER_IP=$(docker inspect -f '{{range.NetworkSettings.Networks}}{{.IPAddress}}{{end}}' "$CONTAINER_NAME")
                    echo "Probing http://${CONTAINER_IP}:8000/health"
                    curl -sf "http://${CONTAINER_IP}:8000/health"
                    echo ""
                '''
            }
        }
    }

    post {
        always {
            archiveArtifacts artifacts: 'trivy-report.json', allowEmptyArchive: true
        }

        success {
            echo "Build, Trivy security scan, and smoke test passed for ${IMAGE_TAG}"
        }

        failure {
            sh 'docker logs "$CONTAINER_NAME" || true'
            echo 'Pipeline failed! Check the logs for details.'
        }

        cleanup {
            sh '''
                docker rm -f "$CONTAINER_NAME" || true
                docker rmi "$IMAGE_TAG" || true
                docker image prune -f || true
            '''
        }
    }
}
