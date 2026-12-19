pipeline {
    agent {
        label "k8s-slave"
    }
   parameters(){
    booleanParam(name: 'Build', defaultValue: true, description: 'Build the docker image')
    choice(name: 'Environment', choices: ['Dev', 'QA', 'Staging', 'Production'], description: 'Select the environment to deploy')
   }
    environment {
        REGISTRY_URL = "docker.io"
        IMAGE_REPO = "dmuralidhar413/i27-helpdesk-ui"
        REGISTRY_CREDENTIALS_ID = credentials('muralidhar')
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
            stage('Push Docker Image'){
                when{
                    expression{
                        return params.Build
                    }
                }
                steps{
                    echo "****************** Pushing Docker Image ******************"
                    sh " docker login -u ${env.REGISTRY_CREDENTIALS_ID_USR} -p ${env.REGISTRY_CREDENTIALS_ID_PSW} ${REGISTRY_URL}"
                    echo "******************** Pushing Docker Image ******************"
                    sh "docker push ${env.IMAGE_NAME}:${env.GIT_COMMIT}"
                
                }
        
        }
    }
}
