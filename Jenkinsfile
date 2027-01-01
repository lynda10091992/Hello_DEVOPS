pipeline {
    agent {
        label 'jenkins-jenkins-agent'
    }

    options { skipDefaultCheckout(true) }

    stages {
        stage('clone') {
            steps {
                // Prépare le dossier de travail Jenkins.
                sh 'git config --global http.version HTTP/1.1'
                retry(3) {
                    checkout scm   // gardez votre ligne de clonage actuelle si elle est différente
               }
            }
        }

        stage('build') {
            steps {
                container('maven') {
                    retry(3) { sh 'mvn -B clean compile' }
                }
            }
        }

        stage('Tests') {
            steps {
                container('maven') {
                dir('.') {
                    // Exécute les tests et génère le rapport JaCoCo.
                    retry(3) { sh 'mvn -B test' }
                    sh 'test -s target/site/jacoco/jacoco.xml'
                }
                }
            }
            post {
                always {
                    junit 'target/surefire-reports/TEST-*.xml'
                    archiveArtifacts(
                        artifacts: 'target/site/jacoco/**',
                        allowEmptyArchive: true
                    )
                }
            }
        }

        stage('packaging') {
            steps {
                container('maven') {
                    retry(3) { sh 'mvn -B -DskipTests package' }
                }
            }
        }

        stage('Analyse SonarQube') {
            steps {
                script {
                    def scannerHome = tool 'SonarScanner'
                    withSonarQubeEnv('SonarQube') {
                        sh """
                            "${scannerHome}/bin/sonar-scanner" -Dsonar.scanner.skipJreProvisioning=true
                        """
                    }
                }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 10, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
            post {
                failure {
                    withSonarQubeEnv(installationName: 'SonarQube', envOnly: true) {
                        sh '''
                            set +x
                            echo "Détail des conditions du Quality Gate :"
                            curl --silent --show-error \
                              --connect-timeout 5 --max-time 15 \
                              --write-out '\\nStatut HTTP : %{http_code}\\n' \
                              -H "Authorization: Bearer $SONAR_AUTH_TOKEN" \
                              "$SONAR_HOST_URL/api/qualitygates/project_status?projectKey=Hello_DEVOPS"
                        '''
                    }
                }
            }
        }
        // Construction et publication de l'image sans Docker Engine grâce à Jib.
        stage('Construction et publication Jib') {
            steps {
                container('maven') {
                // Récupération des identifiants Docker Hub depuis Jenkins.
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKERHUB_USER',
                        passwordVariable: 'DOCKERHUB_TOKEN'
                    )
                ]) {
                    // Exécution de Jib dans le dossier contenant le pom.xml.
                    dir('.') {
                        sh '''
                            set +x
                            set -eu

                            # Construction et publication directe sur Docker Hub.
                            mvn -B \
                              -Dimage.tag=build-$BUILD_NUMBER \
                              jib:build
                        '''
                    }
                }
                }
            }
        }

        stage('Déploiement backend') {
            steps {
                container('ansible') {
                sshagent(credentials: ['backend-ssh-key']) {
                    withCredentials([
                        string(
                            credentialsId: 'backend-sudo-password',
                            variable: 'ANSIBLE_BECOME_PASS'
                        ),
                        string(
                            credentialsId: 'postgres-app-password',
                            variable: 'POSTGRES_APP_PASSWORD'
                        )
                    ]) {
                        dir('.') {
                            sh '''
                                ansible-playbook \
                                  -i localhost, \
                                  ansible/deploy-playbook.yml \
                                  -e "image_tag=build-$BUILD_NUMBER"
                            '''
                        }
                    }
                }
            }
                }
        }

        stage('Affichage') {
            steps {
                echo 'Hello World! lynda from group DevOps'
            }
        }
    }
}
