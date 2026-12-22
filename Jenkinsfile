// Shared file should be added in jenkins settings befor using it shared_ lib repo from Github
// Full CI process Jenkinsfile for taughtshare-CI
@Library('Shared') _
pipeline {
    agent any

    environment{
        SONAR_HOME = tool "Sonar" // Need to use the same name that you added in Jenkins settings
    }

    tools {
        jdk 'JDK21'
        maven 'Maven3'
        nodejs 'NodeJS'
    }

    parameters {
        string(name: 'FRONTEND_DOCKER_TAG', defaultValue: '', description: 'Setting docker image for latest push ')
        string(name: 'BACKEND_DOCKER_TAG', defaultValue: '', description: 'Setting docker image for latest push ')
    }

    stages{
        stage ("Validate Parameters"){
            steps{
                script{
                    if (params.FRONTEND_DOCKER_TAG == '' || params.BACKEND_DOCKER_TAG == ''){
                        error("FRONTEND_DOCKER_TAG and BACKEND_DOCKER_TAG must be provided")
                    }
                }
            }
        }

        stage ("Workspace cleanup"){
            steps{
                script{
                    cleanWs() // Used to clean up after building
                }
            }
        }

        stage("Git: Code Checkout") {
            steps{
                script{
                    code_checkout("https://github.com/Zaid6786/thoughtshare-devops.git", "main")
                }
            }
        }

        stage("Trivy") {
            steps{
                script{
                    dir('thoughtshare-backend') {
                        sh 'mvn dependency:resolve'
                    }
                    trivy_scan()
                }
            }
        }

        stage("OWASP: Dependency check"){
            steps{
                script{
                    owasp_dependency()
                }
            }
        }

        stage("Compile Backend") {
            steps{
                dir('thoughtshare-backend') {
                    sh 'mvn clean compile -DskipTests'
                }
            }
        }

        stage("SonarQube: Code Analysis") {
            steps{
                withSonarQubeEnv('Sonar') {
                    sh '''
                        ${SONAR_HOME}/bin/sonar-scanner \
                        -Dsonar.projectName=taughtshare \
                        -Dsonar.projectKey=taughtshare \
                        -Dsonar.java.binaries=thoughtshare-backend/target/classes
                    '''
                }
            }
        }

        stage("SonarQube: code quality gates"){
            steps{
                script{
                    sonarqube_code_quality()
                }
            }
        }

        stage("Exporting envirnment variables"){
            parallel{
                stage("Backend env setup"){
                    steps{
                        script{
                            dir("Automations"){
                                sh "bash updatebackendnew.sh"
                            }
                        }
                    }
                }

                stage("Frontend env setup"){
                    steps{
                        script{
                            dir("Automations"){
                                sh "bash updatefrontendnew.sh"
                            }
                        }
                    }
                }
            }
        }

        stage("Automated Tests"){
            parallel{
                stage("Backend Unit Tests"){
                    steps{
                        script{
                            dir("thoughtshare-backend"){
                                sh "mvn -B test"
                            }
                        }
                    }
                }

                stage("Frontend Build & Tests"){
                    steps{
                        script{
                            dir("DevOps_app"){
                                sh "npm ci --no-audit --no-fund && npm run build && npm test -- --watch=false"
                            }
                        }
                    }
                }
            }
        }

        stage("Docker: Build Image"){
            steps{
                script{
                    dir('thoughtshare-backend'){
                        docker_build("taughtshare-backend-beta","${params.BACKEND_DOCKER_TAG}","beast66")
                    }
                    dir('DevOps_app'){
                        docker_build("taughtshare-frontend-beta","${params.FRONTEND_DOCKER_TAG}","beast66")
                    }
                }
            }
        }

        stage("Docker: Push to Dockerhub"){
            steps{
                script{
                    docker_push("taughtshare-backend-beta","${params.BACKEND_DOCKER_TAG}","beast66")
                    docker_push("taughtshare-frontend-beta","${params.FRONTEND_DOCKER_TAG}","beast66")
                }
            }
        }
    }

    post{
        success{
            archiveArtifacts artifacts: '*.xml,thoughtshare-backend/target/surefire-reports/*.xml', allowEmptyArchive: true, followSymlinks: false
            build job: "thoughshare-CD", parameters: [ // It will be triggering a new job if it is successfully build (in my case I kept job name as taughtshare-CD)
                string(name: 'FRONTEND_DOCKER_TAG', value: "${params.FRONTEND_DOCKER_TAG}"),
                string(name: 'BACKEND_DOCKER_TAG', value: "${params.BACKEND_DOCKER_TAG}")
            ]
        }
    }
}
