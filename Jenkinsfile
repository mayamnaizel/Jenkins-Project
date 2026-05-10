pipeline {
    agent any

    environment {
        REGISTRY      = "localhost:5001"
        IMAGE_NAME    = "flask-lab-app"
        IMAGE_TAG     = "${BUILD_NUMBER}"
        FULL_IMAGE    = "${REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG}"
    }

    stages {

        stage("Checkout") {
            steps {
                echo "Checking out source code..."
                checkout scm
            }
        }

        stage("Build") {
            steps {
                echo "Building Docker image: ${FULL_IMAGE}"
                sh """
                    docker build \
                        -t ${FULL_IMAGE} \
                        -t ${REGISTRY}/${IMAGE_NAME}:latest \
                        ./app
                """
            }
        }

        stage("Test") {
            steps {
                echo "Running tests inside a temporary container..."
                sh """
                    docker run --rm \
                        --name flask-lab-test-${BUILD_NUMBER} \
                        ${FULL_IMAGE} \
                        python -m pytest test_app.py -v
                """
            }
        }

        stage("Push") {
            steps {
                echo "Pushing image to local registry at ${REGISTRY}..."
                sh "docker push ${FULL_IMAGE}"
                sh "docker push ${REGISTRY}/${IMAGE_NAME}:latest"
                echo "Push complete. Image available at ${FULL_IMAGE}"
            }
        }

        stage("Verify") {
            steps {
                echo "Verifying the image is accessible from the registry..."
                sh """
                    curl -s http://${REGISTRY}/v2/${IMAGE_NAME}/tags/list | python3 -m json.tool
                """
            }
        }

    }

    post {
        success {
            echo "Pipeline succeeded. Image ${FULL_IMAGE} is in your local registry."
        }
        failure {
            echo "Pipeline failed. Check the stage logs above for details."
        }
        always {
            echo "Cleaning up dangling images..."
            sh "docker image prune -f"
        }
    }
}
