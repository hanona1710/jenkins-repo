
stage('Run Docker Container') {
    steps {
        script {
            def ports = [
                dev: '5001',
                stg: '5002',
                prod: '5003'
            ]

            def containerName = "${APP_NAME}-${params.DEPLOY_ENV}-${BUILD_NUMBER}"

            sh """
                docker rm -f ${containerName} 2>/dev/null || true

                docker run -p ${ports[params.DEPLOY_ENV]}:5000 \
                --name ${containerName} \
                -d ${APP_NAME}:${BUILD_NUMBER}

                docker ps
            """
        }
    }
}
