pipeline{
    agent{
        label "k8s-slave"
    }
    environment{
        REGISTRY_URL = "docker.io"
        IMAGE_REPO = "dmuralidhar413/i27-helpdesk-ui"
    }
    stages{
        stage('Prepare tag'){
            steps{
                echo "Using Registry URL: ${REGISTRY_URL}"
                echo "Using Image Repo: ${IMAGE_REPO}"
                echo "Using Git commit hash: ${GIT_COMMIT}"
            }
         
        }
    }
}