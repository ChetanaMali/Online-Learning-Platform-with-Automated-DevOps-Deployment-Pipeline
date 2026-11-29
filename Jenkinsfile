pipeline {
  agent any
  environment {
    IMAGE = "chetanamali/learnsphere"
    APP1  = "52.65.73.31"
    APP2  = "3.25.94.66"
    DBIP  = "10.0.1.234"
  }
  triggers { githubPush() }
  stages {
    stage('Checkout') {
      steps { git branch: 'master', url: 'https://github.com/chetanamali/Online-Learning-Platform-with-Automated-DevOps-Deployment-Pipeline.git' }
    }
    stage('Build & Validate') {
      steps { sh 'test -f index.html && grep -q "<html" index.html && echo "Validation passed"' }
    }
    stage('Docker Build') {
      steps { sh 'docker build -t $IMAGE:$BUILD_NUMBER -t $IMAGE:latest .' }
    }
    stage('Push to Docker Hub') {
      steps {
        withCredentials([usernamePassword(credentialsId: 'dockerhub', usernameVariable: 'U', passwordVariable: 'P')]) {
          sh 'echo $P | docker login -u $U --password-stdin && docker push $IMAGE:$BUILD_NUMBER && docker push $IMAGE:latest'
        }
      }
    }
    stage('Deploy to App Servers') {
      steps {
        script {
          for (h in [env.APP1, env.APP2]) {
            sh "ssh -o StrictHostKeyChecking=no ubuntu@${h} 'docker pull ${IMAGE}:${BUILD_NUMBER} && (docker rm -f learnsphere || true) && docker run -d --name learnsphere --restart always -p 8081:80 -e DB_HOST=${DBIP} -e DB_NAME=learndb -e DB_USER=learnuser -e DB_PASSWORD=learn123 ${IMAGE}:${BUILD_NUMBER}'"
          }
        }
      }
    }
    stage('Verify') {
      steps {
        script {
          for (h in [env.APP1, env.APP2]) {
            sh "ssh -o StrictHostKeyChecking=no ubuntu@${h} 'docker ps | grep learnsphere'"
            sh "curl -s http://${h} | grep -i LearnSphere"
          }
        }
      }
    }
  }
}// placeholder
