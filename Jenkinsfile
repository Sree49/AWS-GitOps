pipeline {
    agent { label "Jenkins-Agent" }
    environment {
              APP_NAME = "app-pipeline"
    }

    stages {
        stage("Cleanup Workspace") {
            steps {
                cleanWs()
            }
        }

        stage("Checkout from SCM") {
               steps {
                   git branch: 'main', credentialsId: 'github3', url: 'https://github.com/Sree49/AWS-GitOps.git'
               }
        }

        stage("Update the Deployment Tags") {
            steps {
                sh """
                   cat deployment.yaml
                   sed -i 's/${APP_NAME}.*/${APP_NAME}:${IMAGE_TAG}/g' deployment.yaml
                   cat deployment.yaml
                """
            }
        }

        stage("Push the changed deployment file to Git") {
            steps {
                sh """
                   git config --global user.name "Sree49"
                   git config --global user.email "sreenija4363@gmail.com"
                   git add deployment.yaml
                   git commit -m "Updated Deployment Manifest"
                """
                withCredentials([gitUsernamePassword(credentialsId: 'github3', gitToolName: 'Default')]) {
                  sh "git push https://github.com/Sree49/AWS-GitOps.git main"
                }
            }
        }
      
    }
}
