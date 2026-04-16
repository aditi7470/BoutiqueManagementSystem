pipeline {
  agent any

  environment {
    APP_SERVICE = 'boutique-app'
    COMPOSE_FILE = 'docker-compose.yml'
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('Install Dependencies') {
      steps {
        sh 'python -m pip install --upgrade pip'
        sh 'python -m pip install -r requirements.txt'
      }
    }

    stage('Validate Application') {
      steps {
        sh 'python -m py_compile myApp.py'
      }
    }

    stage('Build & Deploy') {
      steps {
        sh 'docker-compose -f ${COMPOSE_FILE} up -d --build ${APP_SERVICE}'
      }
    }
  }

  post {
    success {
      echo 'Jenkins pipeline completed successfully.'
    }
    failure {
      echo 'Pipeline failed. Review the Jenkins logs for details.'
    }
  }
}
