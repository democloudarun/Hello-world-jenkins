pipeline {
  agent none

  stages {

    stage('Run Java File') {
      when {
        expression { fileExists('HelloWorld.java') }
      }
      agent {
        docker {
          image 'maven:3.8.1-adoptopenjdk-11'
          reuseNode false
        }
      }
      steps {
        sh '''
          echo "Running Java inside Maven container"
          javac HelloWorld.java
          java HelloWorld
        '''
      }
    }

    stage('Run Node File') {
      when {
        expression { fileExists('server.js') }
      }
      agent {
        docker {
          image 'node:16-alpine'
          reuseNode false
        }
      }
      steps {
        sh '''
          echo "Running Node inside Node container"
          node server.js
        '''
      }
    }
  }
}
