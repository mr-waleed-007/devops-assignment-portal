pipeline {
    agent {
        label 'sp23-bcs-025-linux'
    }

    triggers {
        pollSCM('* * * * *')
    }

    environment {
        RECEIVER_URL = 'http://host.docker.internal:5001/report'
        GITHUB_REPOSITORY = 'mr-waleed-007/devops-assignment-portal'
    }

    stages {
        stage('Checkout') {
            steps {
                script {
                    def scmVars = checkout scm
                    env.GIT_COMMIT = scmVars.GIT_COMMIT ?: env.GIT_COMMIT ?: 'local'
                    env.GIT_BRANCH = scmVars.GIT_BRANCH ?: env.GIT_BRANCH ?: 'main'
                }
            }
        }

        stage('Environment Check') {
            steps {
                sh '''
                    echo "Job Name:     ${JOB_NAME}"
                    echo "Build Number: ${BUILD_NUMBER}"
                    echo "Agent Name:   ${NODE_NAME}"
                    echo "Branch:       ${GIT_BRANCH}"
                    echo "Commit SHA:   ${GIT_COMMIT}"
                    python3 --version
                    git --version
                '''
            }
        }

        stage('Install Dependencies') {
            steps {
                sh '''
                    python3 -m venv .venv
                    . .venv/bin/activate
                    python -m pip install --upgrade pip
                    pip install -r requirements.txt
                '''
            }
        }

        stage('Test') {
            steps {
                catchError(buildResult: 'FAILURE', stageResult: 'FAILURE') {
                    sh '''
                        rm -f junit.xml testreport.json
                        . .venv/bin/activate
                        python -m pytest -v --junitxml=junit.xml
                    '''
                }
            }
        }

        stage('Generate Report') {
            steps {
                withEnv([
                    "GITHUB_REF_NAME=${env.GIT_BRANCH ?: 'main'}",
                    "GITHUB_SHA=${env.GIT_COMMIT ?: 'local'}",
                    "GITHUB_RUN_ID=${env.BUILD_ID ?: env.BUILD_NUMBER}",
                    "GITHUB_RUN_NUMBER=${env.BUILD_NUMBER ?: '0'}"
                ]) {
                    sh '''
                        . .venv/bin/activate
                        python scripts/build_report.py --junit junit.xml --out testreport.json
                        cat testreport.json
                    '''
                }
            }
        }

        stage('Archive Artifacts') {
            steps {
                archiveArtifacts artifacts: 'testreport.json, junit.xml', fingerprint: true
            }
        }

        stage('Send Report') {
            steps {
                sh '''
                    . .venv/bin/activate
                    python scripts/send_report.py testreport.json
                '''
            }
        }
    }
}
