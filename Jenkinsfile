pipeline {
    agent {
        label "k8s-slave"
    }
   parameters{
    booleanParam(name: 'Build', defaultValue: true, description: 'Build the docker image')
    choice(name: 'Environment', choices: ['Dev', 'QA', 'Staging', 'Production'], description: 'Select the environment to deploy')
    booleanParam(name: 'SKIP_SONAR', defaultValue: false, description: 'SKIP SONAR ANALAYSIS')
   }
    environment {
        REGISTRY_URL = "docker.io"
        IMAGE_REPO = "dmuralidhar413/i27-helpdesk-ui"
        REGISTRY_CREDENTIALS_ID = credentials('muralidhar')
        CLUSTER_DEV_NAME = "np-cluster"
        CLUSTER_DEV_REGION = "us-east4"
        CLUSTER_DEV_ID = "project-5ccd9b4f-1ee5-4dd5-ad1"

        // gcloud container clusters get-credentials np-cluster --region us-east4 --project project-5ccd9b4f-1ee5-4dd5-ad1
    }


    stages {
        stage('Prepare tag') {
            when {
                expression{
                    return params.Build
                }
            }
            steps {
                script {

                    env.IMAGE_NAME = env.REGISTRY_URL + "/" + env.IMAGE_REPO

                    switch(params.Environment){
                        case 'Dev':
                            env.NEXT_PUBLIC_API_BASE_URL = 'http://34.55.179.47:8080'
                            break
                        case 'QA':
                            env.NEXT_PUBLIC_API_BASE_URL = 'http://qa.gateway.i27helpdesk.com'
                            break
                        case 'Staging':
                            env.NEXT_PUBLIC_API_BASE_URL = 'http://staging.gateway.i27helpdesk.com'
                            break
                        case 'Production':
                            env.NEXT_PUBLIC_API_BASE_URL = 'http://gateway.i27helpdesk.com'
                            break
                    }
                    echo "Using Registry URL: ${env.REGISTRY_URL}"
                    echo "Using Image Repo: ${env.IMAGE_REPO}"
                    echo "Using Git commit hash: ${env.GIT_COMMIT}"
                    echo "Full Image Name: ${env.IMAGE_NAME}:${env.GIT_COMMIT}"
                }
            }
        }
        stage('Sonar Analysis'){
            when{
                expression{
                    return params.Build && !params.SKIP_SONAR
                }
            }
            steps{
                echo " ******** Running SOnar Analysis ********"
            }
        }
        stage('Quality Gate'){
            when{
                expression{
                    return params.Build && !params.SKIP_SONAR    
                }
            }
            steps{
                echo " ******** Checking Quality Gate ********"
            }
        }
        stage('Build Docker Image'){
            when{
                expression{
                    return params.Build
                }
            }
            steps{
                sh """
                    docker build -t ${env.IMAGE_NAME}:${env.GIT_COMMIT} --build-arg NEXT_PUBLIC_API_BASE_URL=${env.NEXT_PUBLIC_API_BASE_URL} .
                """
                }
        }
        stage('Push Docker Image.'){
                when{
                    expression{
                        return params.Build
                    }
                }
            
            steps {
                echo "******** Logging into Docker Registry ********"

                sh '''
                    printf '%s' "$REGISTRY_CREDENTIALS_ID_PSW" | docker login \
                    -u "$REGISTRY_CREDENTIALS_ID_USR" \
                    --password-stdin "$REGISTRY_URL"
                '''

                echo "****** Pushing Docker Image to Registry ******"

                sh '''
                    docker push "${IMAGE_NAME}:${GIT_COMMIT}"
                '''
            }

        
        }
        stage('GKE Auth'){
            when{
                expression{
                    return params.Environment == 'Dev'
                }
            }
           
        steps {
            sh '''
             echo "******** AUTHs ********"

            gcloud container clusters get-credentials ${CLUSTER_DEV_NAME} --region ${CLUSTER_DEV_REGION} --project ${CLUSTER_DEV_ID}

            echo "******** GKE Authentication Completed ********"

            kubectl get nodes
            '''
    }
}
        stage('Deploy to Dev'){
            when{
                expression{
                    return params.Build && params.Environment == 'Dev'
                }
            }
            steps{
                script{
                    env.NAMESPACE = "i27helpdesk-ui-dev"
                sh '''
                echo "******** Deploying to Dev ********"
                kubectl get pods -n ${NAMESPACE}
                sed -i "s|\\${NAMESPACE}|${NAMESPACE}|g" k8s/*.yaml
                sed -i "s|\\${IMAGE_NAME}|${IMAGE_NAME}|g" k8s/deploy.yaml
                sed -i "s|\\${IMAGE_TAG}|${GIT_COMMIT}|g" k8s/deploy.yaml
                kubectl apply -f k8s/
                '''
                }   
            }
        }
    }
 }

                    // gcloud container clusters get-credentials ${DEV_CLUSTER_NAME} --region ${DEV_CLUSTER_REGION} --project ${DEV_CLUSTER_PROJECT_ID}
