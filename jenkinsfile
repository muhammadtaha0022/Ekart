pipeline {
    agent any

    tools {
        jdk "jdk11"
        maven "maven3"
    }
    
    
    parameters {
    string(
        name: 'DEPLOY_TAG',
        defaultValue: '',
        description: 'Enter Docker image tag. Leave empty to deploy current build.'
    )
}

    environment {
        SCANNER_HOME = tool 'sonar-scanner'
        DOCKER_BUILDKIT = '1'

        NVD_API_KEY = credentials('nvd-api-key')
        DOCKERHUB = credentials('dockerhubcred')
    }

    stages {

        stage('Git Checkout') {
            steps {
                git branch: 'main',
                    changelog: false,
                    poll: false,
                    url: 'https://github.com/muhammadtaha0022/Ekart.git'
            }
        }

        stage('Compile') {
            steps {
                sh 'mvn clean compile'
            }
        }

        stage('Parallel Security Analysis') {
            parallel {

                stage('SonarQube Analysis') {
                    steps {
                        withSonarQubeEnv('SonarQube') {
                            sh """
                                ${SCANNER_HOME}/bin/sonar-scanner \
                                -Dsonar.projectKey=Ekart \
                                -Dsonar.projectName=Ekart \
                                -Dsonar.sources=. \
                                -Dsonar.exclusions=dependency-check-report/**,trivy-report.html,trivy-html.tpl
                            """
                        }
                    }
                }

                stage('OWASP Dependency Check') {
                    steps {
                        sh 'mkdir -p dependency-check-report'

                        dependencyCheck(
                            additionalArguments: "--scan ./ --format HTML --format XML --out dependency-check-report --nvdApiKey ${NVD_API_KEY}",
                            odcInstallation: 'dp'
                        )

                        dependencyCheckPublisher(
                            pattern: 'dependency-check-report/dependency-check-report.xml'
                        )
                    }
                }
            }
        }

        stage('Build Application') {
            steps {
                sh 'mvn clean package -DskipTests'
            }
        }

        stage('Docker Build') {
            steps {
                sh '''
                    docker build -t tahadevelopers/ekart:${BUILD_NUMBER} -f docker/Dockerfile .
                '''
            }
        }

        stage('Trivy Image Scan') {
            steps {
                sh '''
                    wget -q https://raw.githubusercontent.com/aquasecurity/trivy/main/contrib/html.tpl -O trivy-html.tpl

                    trivy image \
                    --severity HIGH,CRITICAL \
                    --format template \
                    --template "@trivy-html.tpl" \
                    --output trivy-report.html \
                    tahadevelopers/ekart:${BUILD_NUMBER}
                '''
            }
        }

        stage('Docker Push') {
            steps {
                sh '''
                    echo "$DOCKERHUB_PSW" | docker login \
                    -u "$DOCKERHUB_USR" --password-stdin

                    docker push tahadevelopers/ekart:${BUILD_NUMBER}

                    docker logout
                '''
            }
        }

        stage('Approval') {
            steps {
                input message: 'Do you approve deployment?',
                      ok: 'Approve'
            }
        }

       stage('Deploy') {
    steps {
        script {
            def deployTag = params.DEPLOY_TAG?.trim() ?: env.BUILD_NUMBER

            if (!(deployTag ==~ /^[a-zA-Z0-9_.-]+$/)) {
                error("Invalid Docker image tag: ${deployTag}")
            }

            echo "Deploying Ekart image tag: ${deployTag}"

            sshagent(credentials: ['deployment-server-key']) {
                sh """
                    ssh -o StrictHostKeyChecking=no ubuntu@ec2-54-205-203-90.compute-1.amazonaws.com '
                        sudo docker pull tahadevelopers/ekart:${deployTag} &&
                        (sudo docker stop ekart || true) &&
                        (sudo docker rm ekart || true) &&
                        sudo docker run -d --name ekart -p 8070:8070 tahadevelopers/ekart:${deployTag}
                    '
                """
            }
        }
    }
}
    }

    post {
        success {
            emailext(
                subject: "SUCCESS: ${JOB_NAME} - Build #${BUILD_NUMBER}",
                body: """
                    <h2>Pipeline Successful!</h2>
                    <p>Project: ${JOB_NAME}</p>
                    <p>Build Number: ${BUILD_NUMBER}</p>
                    <p>Status: SUCCESS</p>
                    <p>Security Scans: Completed</p>
                    <p>Deployment: Successful</p>
                """,
                to: 'itfati07@gmail.com',
                mimeType: 'text/html',
                attachmentsPattern: 'dependency-check-report/dependency-check-report.html,trivy-report.html',
                attachLog: true
            )
        }

        failure {
            emailext(
                subject: "FAILED: ${JOB_NAME} - Build #${BUILD_NUMBER}",
                body: """
                    <h2>Pipeline Failed!</h2>
                    <p><b>Project:</b> ${JOB_NAME}</p>
                    <p><b>Build Number:</b> ${BUILD_NUMBER}</p>
                    <p><b>Status:</b> FAILURE</p>
                    <p><b>Build URL:</b> ${BUILD_URL}</p>
                """,
                to: 'itfati07@gmail.com',
                mimeType: 'text/html'
            )
        }
    }
}
