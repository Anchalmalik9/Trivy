pipeline {
    agent any

    environment {
        IMAGE = "simple-trivy-demo:${BUILD_NUMBER}"
    }

    stages {
        stage('Checkout') {
            steps { checkout scm }
        }

        stage('Build Image') {
            steps { sh 'docker build -t $IMAGE .' }
        }

        stage('Trivy Scan') {
            steps {
                // Report (all severities) saved as an artifact
                sh '''
                  docker run --rm -v /var/run/docker.sock:/var/run/docker.sock \
                    -v trivy-cache:/root/.cache/ \
                    aquasec/trivy:latest image \
                    --format table --output /dev/stdout $IMAGE | tee trivy-report.txt
                '''
                // Gate: fail the build on HIGH/CRITICAL vulnerabilities
                sh '''
                  docker run --rm -v /var/run/docker.sock:/var/run/docker.sock \
                    -v trivy-cache:/root/.cache/ \
                    aquasec/trivy:latest image \
                    --exit-code 1 --severity HIGH,CRITICAL --ignore-unfixed $IMAGE
                '''
            }
        }
    }

    post {
        always { archiveArtifacts artifacts: 'trivy-report.txt', allowEmptyArchive: true }
    }
}