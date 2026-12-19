pipeline {
    agent {
        label "k8s-slave"
    }

    environment {
        REGISTRY_URL = "docker.io"
        IMAGE_REPO = "dmuralidhar413/i27-helpdesk-ui"
    }

    stages {
        stage('Prepare tag') {
            steps {
                script {

                    // env.IMAGE_NAME = "${env.REGISTRY_URL}/${env.IMAGE_REPO}"
                    echo "Using Registry URL: ${env.REGISTRY_URL}"
                    echo "Using Image Repo: ${env.IMAGE_REPO}"
                    echo "Using Git commit hash: ${env.GIT_COMMIT}"
                    echo "Full Image Name: ${env.REGISTRY_URL}/${env.IMAGE_REPO}:${env.GIT_COMMIT}"
                }
            }
        }
    }
}
// stage('Build Docker Image'){
        //     steps{
        //         sh """
        //             docker build -t ${REGISTRY_URL}/${IMAGE_REPO}:${GIT_COMMIT} --build-arg NEXT_PUBLIC_API_BASE_URL=http://34.55.179.47:8080 .
        //         """
        //         }
        //     }
        // }