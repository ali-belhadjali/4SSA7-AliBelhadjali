// Pipeline atelier 4 : build + images Docker + push Docker Hub + déploiement
// Prérequis Jenkins : identifiant Docker Hub avec l'ID "dockerhub" (Manage Jenkins -> Credentials).
pipeline {
  agent any
  environment {
    DOCKERHUB_USER = 'alibelhadjali'
  }
  stages {
    stage('Checkout') {
      steps { git branch: 'main', url: 'https://github.com/ali-belhadjali/4SSA7-AliBelhadjali.git' }
    }
    stage('Build backend') {
      steps { dir('backend') { sh 'mvn -B clean package -DskipTests' } }
    }
    stage('Build images') {
      steps { sh 'docker compose build' }
    }
    stage('Push images') {
      steps {
        withCredentials([usernamePassword(credentialsId: 'dockerhub', usernameVariable: 'U', passwordVariable: 'P')]) {
          sh '''
            echo "$P" | docker login -u "$U" --password-stdin
            docker tag alibelhadjali_4ssa7_gestionprojets-backend:latest  $DOCKERHUB_USER/alibelhadjali_4ssa7_gestionprojets-backend:latest
            docker tag alibelhadjali_4ssa7_gestionprojets-frontend:latest $DOCKERHUB_USER/alibelhadjali_4ssa7_gestionprojets-frontend:latest
            docker push $DOCKERHUB_USER/alibelhadjali_4ssa7_gestionprojets-backend:latest
            docker push $DOCKERHUB_USER/alibelhadjali_4ssa7_gestionprojets-frontend:latest
          '''
        }
      }
    }
    stage('Deploy') {
      steps { sh 'docker compose up -d' }
    }
    stage('Test API') {
      steps {
        sh '''
          for i in $(seq 1 60); do
            r=$(curl -s -m 3 localhost:4200/api/entreprise/all)
            case "$r" in "["*) echo "API OK : $r"; exit 0;; esac
            sleep 2
          done
          echo "API ne repond pas"; docker compose logs --tail=30 backend; exit 1
        '''
      }
    }
  }
}
