@'
pipeline {
  agent any

  environment {
    DOCKERHUB   = credentials('dockerhub-credentials')
    IMAGE_BACK  = "chaimadh/gestionprojets-backend"
    IMAGE_FRONT = "chaimadh/gestionprojets-frontend"
    TAG         = "${env.BUILD_NUMBER}"
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('Build images') {
      steps {
        sh 'docker build -t $IMAGE_BACK:$TAG -t $IMAGE_BACK:latest ./backend'
        sh 'docker build -t $IMAGE_FRONT:$TAG -t $IMAGE_FRONT:latest ./frontend'
      }
    }

    stage('Push Docker Hub') {
      steps {
        sh 'echo $DOCKERHUB_PSW | docker login -u $DOCKERHUB_USR --password-stdin'
        sh 'docker push $IMAGE_BACK:$TAG'
        sh 'docker push $IMAGE_BACK:latest'
        sh 'docker push $IMAGE_FRONT:$TAG'
        sh 'docker push $IMAGE_FRONT:latest'
      }
    }
  }

  post {
    always {
      sh 'docker logout'
    }
  }
}
'@ | Set-Content -Path .\Jenkinsfile -Encoding ascii

vagrant upload .\Jenkinsfile /home/vagrant/DevOps-AppGestionDesProjets/Jenkinsfile
