pipeline {
  agent any

  environment {
    DOCKERHUB    = credentials('dockerhub-credentials')
    LOCAL_IMAGE  = "backend-app:latest"
    REMOTE_IMAGE = "chaimadh/backend-app:latest"
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('Build & Test Maven') {
      steps {
        dir('backend') {
          sh 'mvn -B clean package -DskipTests'
        }
      }
    }

    stage('Docker Build') {
      steps {
        sh 'docker build -t $LOCAL_IMAGE ./backend'
      }
    }

    stage('Docker Push') {
      steps {
        sh 'echo $DOCKERHUB_PSW | docker login -u $DOCKERHUB_USR --password-stdin'
        sh 'docker tag $LOCAL_IMAGE $REMOTE_IMAGE'
        retry(3) {
          sh 'docker push $REMOTE_IMAGE'
        }
      }
    }

    stage('Deploiement MySQL') {
      steps {
        sh '''
          docker network create app-network || true
          docker rm -f mysql || true
          docker run -d --name mysql --network app-network \
            -e MYSQL_ROOT_PASSWORD=root \
            -e MYSQL_DATABASE=test_db \
            -v mysql-cd-data:/var/lib/mysql \
            mysql:8.0
          for i in $(seq 1 30); do
            docker exec mysql mysqladmin ping -h localhost -proot --silent && break
            sleep 3
          done
        '''
      }
    }

    stage('Deploiement backend-app') {
      steps {
        sh '''
          docker stop backend-app || true
          docker rm backend-app || true
          docker pull $REMOTE_IMAGE
          docker run -d --name backend-app --network app-network \
            -p 8081:8080 \
            -e SPRING_DATASOURCE_URL="jdbc:mysql://mysql:3306/test_db?createDatabaseIfNotExist=true" \
            -e SPRING_DATASOURCE_USERNAME=root \
            -e SPRING_DATASOURCE_PASSWORD=root \
            -e SPRING_JPA_HIBERNATE_DDL_AUTO=update \
            $REMOTE_IMAGE
        '''
      }
    }

    stage('Verification') {
      steps {
        sh 'sleep 25'
        sh 'docker ps'
        sh 'docker logs backend-app --tail 50'
      }
    }
  }

  post {
    always {
      sh 'docker logout || true'
    }
  }
}
