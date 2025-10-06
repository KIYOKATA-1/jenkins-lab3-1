pipeline {
  agent any
  stages {
    stage('Build') {
      agent { docker { image 'maven:3.8.5-openjdk-11' } }
      steps {
        sh 'mvn clean package -DskipTests'
      }
    }
    stage('Build Docker Image') {
      steps {
        script {
          def app = docker.build("your_dockerhub_username/jenkins-lab")
        }
      }
    }
    stage('Push Docker Image') {
      steps {
        script {
          docker.withRegistry('', 'dockerhub-creds') {
            docker.image("your_dockerhub_username/jenkins-lab").push("latest")
          }
        }
      }
    }
  }
}
