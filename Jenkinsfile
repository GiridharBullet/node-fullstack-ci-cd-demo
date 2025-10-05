pipeline {
  agent any

  environment {
    REGISTRY = 'myregistry.example.com/myorg' // change to your registry
    BACKEND_IMAGE = "${env.REGISTRY}/example-backend"
    FRONTEND_IMAGE = "${env.REGISTRY}/example-frontend"
    BACKEND_TAG = "v${env.BUILD_ID}"
    FRONTEND_TAG = "v${env.BUILD_ID}"
    // Credentials IDs configured in Jenkins
    DOCKER_CRED = 'DOCKER_REGISTRY_CRED' 
    SSH_CRED = 'SSH_DEPLOY_CRED'
    DEPLOY_HOST = 'deploy.example.com' // change to your deploy server
    DEPLOY_USER = 'deployuser'         // change accordingly
    DEPLOY_DIR = '/home/deployuser/app' // directory on target server where docker-compose is or will be
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('Build Backend Image') {
      steps {
        dir('backend') {
          script {
            sh "docker build -t ${BACKEND_IMAGE}:${BACKEND_TAG} -f Dockerfile ."
          }
        }
      }
    }

    stage('Build Frontend Image') {
      steps {
        dir('frontend') {
          script {
            sh "docker build -t ${FRONTEND_IMAGE}:${FRONTEND_TAG} -f Dockerfile ."
          }
        }
      }
    }

    stage('Login & Push Images') {
      steps {
        withCredentials([usernamePassword(credentialsId: "${DOCKER_CRED}", usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PSW')]) {
          sh """
            echo "$DOCKER_PSW" | docker login ${REGISTRY} -u "$DOCKER_USER" --password-stdin
            docker push ${BACKEND_IMAGE}:${BACKEND_TAG}
            docker push ${FRONTEND_IMAGE}:${FRONTEND_TAG}
            docker logout ${REGISTRY}
          """
        }
      }
    }

    stage('Prepare remote deployment files') {
      steps {
        // create a small docker-compose.yml on the fly that references the new images
        script {
          def compose = """
version: "3.8"
services:
  backend:
    image: ${BACKEND_IMAGE}:${BACKEND_TAG}
    ports:
      - "4000:4000"
  frontend:
    image: ${FRONTEND_IMAGE}:${FRONTEND_TAG}
    ports:
      - "8080:80"
"""
          writeFile file: "remote-docker-compose.yml", text: compose
          archiveArtifacts artifacts: "remote-docker-compose.yml", fingerprint: true
        }
      }
    }

    stage('Deploy to server via SSH') {
      steps {
        // Copy docker-compose to remote host and run docker-compose up -d
        sshagent (credentials: ["${SSH_CRED}"]) {
          sh """
            scp -o StrictHostKeyChecking=no remote-docker-compose.yml ${DEPLOY_USER}@${DEPLOY_HOST}:${DEPLOY_DIR}/docker-compose.yml
            ssh -o StrictHostKeyChecking=no ${DEPLOY_USER}@${DEPLOY_HOST} 'cd ${DEPLOY_DIR} && docker-compose pull && docker-compose up -d --remove-orphans'
          """
        }
      }
    }
  }

  post {
    success {
      echo "Deployment succeeded: frontend -> http://${DEPLOY_HOST}:8080 , backend -> http://${DEPLOY_HOST}:4000"
    }
    failure {
      echo "Build or deployment failed"
    }
  }
}
