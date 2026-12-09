
pipeline {
    agent any

    parameters {
        choice(
            name: 'DEPLOY_ENV',
            choices: ['dev', 'stg', 'prod'],
            description: 'Choose deployment environment'
        )
    }

    environment {
        APP_NAME = 'app-hello-nti'
        REPO_URL = 'https://github.com/MohamedMagdy840/jenkins-repo.git'
    }

    stages {

        stage('Getting Repo files') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh """
                    docker build -t ${APP_NAME}:${BUILD_NUMBER} .
                """
            }
        }

        stage('Push Docker Image') {
            steps {
                script {
                    withCredentials([
                        usernamePassword(
                            credentialsId: 'docker',
                            usernameVariable: 'DOCKER_USERNAME',
                            passwordVariable: 'DOCKER_PASSWORD'
                        )
                    ]) {

                        def imageName = "${APP_NAME}-${params.DEPLOY_ENV}"

                        withEnv(["IMAGE_NAME=${imageName}"]) {
                            sh '''
                                echo "$DOCKER_PASSWORD" | docker login \
                                    -u "$DOCKER_USERNAME" --password-stdin

                                docker tag $APP_NAME:$BUILD_NUMBER \
                                    $DOCKER_USERNAME/$IMAGE_NAME:$BUILD_NUMBER

                                docker tag $APP_NAME:$BUILD_NUMBER \
                                    $DOCKER_USERNAME/$IMAGE_NAME:latest

                                docker push $DOCKER_USERNAME/$IMAGE_NAME:$BUILD_NUMBER

                                docker push $DOCKER_USERNAME/$IMAGE_NAME:latest

                                docker logout
                            '''
                        }
                    }
                }
            }
        }

        stage('Run Docker Container') {
            steps {
                sh """
                    docker run -p 5000:5000 \
                    --name ${APP_NAME}-${params.DEPLOY_ENV}-${BUILD_NUMBER} \
                    -d ${APP_NAME}:${BUILD_NUMBER}

                    docker ps
                """
            }
        }
    }

    post {
        success {
            echo "Successfully deployed ${APP_NAME} to ${params.DEPLOY_ENV}"
        }

        failure {
            echo "Pipeline failed!"
        }

        always {
            echo "Pipeline execution finished."
        }
    }
}
