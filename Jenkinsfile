pipeline {
  agent any
  tools {
    jdk 'jdk-17'
    nodejs 'node-js'
  }
  environment {
    SCANNER_HOME = tool 'sonar'
    IMAGE = 'drisyadileep/varieties:a1'
  }
  stages {
    stage('cleanWS') {
      steps { cleanWs() }
    }
    stage('Code') {
      steps { git branch: 'master', url: 'https://github.com/Drisyadileep13/varieties-delivery-app.git' }
    }
    stage('QAT') {
      steps {
        withSonarQubeEnv('sonar') {
          sh """$SCANNER_HOME/bin/sonar-scanner \
            -Dsonar.projectName=varieties \
            -Dsonar.projectKey=varieties"""
        }
      }
    }
    stage('install-dependencies') {
      steps { sh 'npm install' }
    }
    stage('dp-check') {
      steps {
        dependencyCheck additionalArguments: '--scan ./ --disableYarnAudit --disableNodeAudit', odcInstallation: 'dp-check'
        dependencyCheckPublisher pattern: '**/dependency-check-report.xml'
      }
    }
    stage('image-build') {
      steps { sh 'docker build -t $IMAGE .' }
    }
    stage('trivy-fs') {
      steps { sh 'trivy fs . > trivyfs.txt' }
    }
    stage('image-scan') {
      steps { sh 'trivy image $IMAGE' }
    }
    stage('image-push') {
      steps {
        script {
          withDockerRegistry(credentialsId: 'dockerhub') {
            sh 'docker push $IMAGE'
          }
        }
      }
    }
    stage('deploy-container') {
      steps {
        sh 'docker rm -f c1 || true'
        sh 'docker run -itd --name c1 -p 3000:3000 $IMAGE'
      }
    }
  }
}
