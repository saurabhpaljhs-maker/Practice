pipeline {
    
    // WHERE TO RUN
    agent any
    
    
    // VARIABLES (You can change these!)
    environment {
        PROJECT_NAME = "practice-app"
        BUILD_VERSION = "v1.0"
        DOCKER_USERNAME = "sauraabh"
    }
    
    
    // MAIN WORK
    stages {
        
        // STAGE 1
        stage('Checkout') {
            steps {
                echo "=================================="
                echo "STAGE 1: Getting code from GitHub"
                echo "=================================="
                
                // Use CORRECT variable name!
                echo "Project: ${PROJECT_NAME}"
                
                // Simulate checking out code
                sh 'echo "Code checkout in progress..."'
                sh 'echo "Branch: main"'
                sh 'echo "Repository: https://github.com/saurabhpaljhs-maker/Practice.git"'
                
                echo "✅ Checkout completed!"
            }
        }
        
        
        // STAGE 2
        stage('Build') {
            steps {
                echo "=================================="
                echo "STAGE 2: Building Docker image"
                echo "=================================="
                
                // Use CORRECT variable names!
                echo "Image Name: ${DOCKER_USERNAME}/${PROJECT_NAME}"
                echo "Build Version: ${BUILD_VERSION}"
                echo "Build Number: ${BUILD_NUMBER}"
                
                // Simulate building
                sh 'echo "Building Docker image..."'
                sh 'echo "docker build -t ${DOCKER_USERNAME}/${PROJECT_NAME}:${BUILD_VERSION} ."'
                
                echo "✅ Build completed!"
            }
        }
        
        
        // STAGE 3
        stage('Test') {
            steps {
                echo "=================================="
                echo "STAGE 3: Running tests"
                echo "=================================="
                
                // Simulate running tests
                sh 'echo "Running unit tests..."'
                sh 'echo "Test 1: PASSED ✅"'
                sh 'echo "Test 2: PASSED ✅"'
                sh 'echo "Test 3: PASSED ✅"'
                
                echo "✅ All tests passed!"
            }
        }
        
        
        // STAGE 4
        stage('Push to Registry') {
            steps {
                echo "=================================="
                echo "STAGE 4: Pushing image to registry"
                echo "=================================="
                
                // Print registry details
                echo "Registry: docker.io"
                echo "Username: ${DOCKER_USERNAME}"
                
                // Simulate pushing
                sh 'echo "Pushing ${DOCKER_USERNAME}/${PROJECT_NAME}:${BUILD_VERSION} to registry..."'
                sh 'echo "Image pushed successfully!"'
                
                echo "✅ Push completed!"
            }
        }
        
        
        // STAGE 5
        stage('Deploy') {
            steps {
                echo "=================================="
                echo "STAGE 5: Deploying to Kubernetes"
                echo "=================================="
                
                // Simulate deployment
                sh 'echo "Deploying to production..."'
                sh 'echo "Namespace: default"'
                sh 'echo "Deployment: ${PROJECT_NAME}-deployment"'
                
                echo "✅ Deployment completed!"
            }
        }
        
    }
    
    
    // AFTER PIPELINE ENDS
    post {
        always {
            echo "=========================================="
            echo "Pipeline finished! Cleaning up..."
            echo "=========================================="
        }
        
        success {
            echo ""
            echo "✅✅✅ SUCCESS! ✅✅✅"
            echo "Application ${PROJECT_NAME} v${BUILD_VERSION} deployed!"
            echo ""
        }
        
        failure {
            echo ""
            echo "❌❌❌ FAILED! ❌❌❌"
            echo "Something went wrong. Check logs above!"
            echo ""
        }
    }
    
}