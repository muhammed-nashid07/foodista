
pipeline {
    agent any

    environment {
        DOCKER_CREDENTIALS_ID = 'docker-cred'
        DOCKER_IMAGE          = 'muhammedsufiyan/foodista'
        SONAR_SERVER_NAME     = 'sonarqube-env'
        SONAR_SCANNER_TOOL    = 'sonar-scanner'
        GIT_CREDENTIALS_ID    = 'github-cred'
        MANIFEST_REPO         = 'https://github.com/suficapz/foodista.git'
        MANIFEST_BRANCH       = 'main'
    }

    stages {

        stage('Checkout Source Code') {
            steps {
                echo 'Source code checked out successfully'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                script {
                    def scannerHome = tool "${SONAR_SCANNER_TOOL}"

                    withSonarQubeEnv("${SONAR_SERVER_NAME}") {
                        sh """
                            ${scannerHome}/bin/sonar-scanner \
                            -Dsonar.projectKey=foodista-key \
                            -Dsonar.projectName=foodista-project \
                            -Dsonar.sources=.
                        """
                    }
                }
            }
        }

        stage('Build & Post Docker Image') {
            steps {
                script {
                    withCredentials([
                        usernamePassword(
                            credentialsId: "${DOCKER_CREDENTIALS_ID}",
                            usernameVariable: 'DOCKER_USER',
                            passwordVariable: 'DOCKER_PASS'
                        )
                    ]) {
                        sh '''
                            set -e

                            echo "$DOCKER_PASS" | docker login \
                                -u "$DOCKER_USER" --password-stdin

                            docker build \
                                -t "$DOCKER_USER/foodista:$BUILD_NUMBER" \
                                -t "$DOCKER_USER/foodista:latest" \
                                -f Dockerfile .

                            docker push "$DOCKER_USER/foodista:$BUILD_NUMBER"
                            docker push "$DOCKER_USER/foodista:latest"

                            docker logout
                        '''
                    }
                }
            }
        }

        stage('Update Manifest Repo') {
            steps {
                script {
                    dir('manifest-workspace') {

                        deleteDir()

                        withCredentials([
                            usernamePassword(
                                credentialsId: "${GIT_CREDENTIALS_ID}",
                                usernameVariable: 'GH_USER',
                                passwordVariable: 'GH_TOKEN'
                            )
                        ]) {

                            sh '''
                                set -e

                                git clone \
                                    "https://${GH_USER}:${GH_TOKEN}@github.com/suficapz/foodista.git" \
                                    .

                                git checkout "$MANIFEST_BRANCH"

                                echo "Repository files:"
                                find . -name Deployment.yaml

                                test -f foodista/manifests/Deployment.yaml

                                sed -i "/name: foodista/{n;s|image:.*|image: ${DOCKER_IMAGE}:${BUILD_NUMBER}|;}" \
                                    foodista/manifests/Deployment.yaml

                                git config user.name "suficapz"
                                git config user.email "sufiyanathikal@gmail.com"

                                git add foodista/manifests/Deployment.yaml

                                if ! git diff --cached --quiet; then
                                    git commit -m "Update foodista image to ${BUILD_NUMBER} [skip ci]"
                                    git push origin "$MANIFEST_BRANCH"
                                else
                                    echo "No changes to commit"
                                fi
                            '''
                        }
                    }
                }
            }
        }
    }

    post {
        success {
            echo 'Pipeline executed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check the stage logs.'
        }
    }
}
