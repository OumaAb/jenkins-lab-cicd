
pipeline {
    agent any

    options {
    skipDefaultCheckout(true)
}

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Installing Python dependencies...'

                sh '''
                    python3 --version
                    python3 -m venv .venv
                    .venv/bin/python -m pip install --upgrade pip
                    .venv/bin/python -m pip install \
                        --cache-dir "$HOME/.cache/pip" \
                        -r requirements.txt
                '''
            }
        }

        stage('Lint') {
            steps {
                echo 'Vérification du style avec flake8...'
                sh 'python3 -m venv .venv'
                sh '.venv/bin/pip install flake8'
                sh '.venv/bin/flake8 app.py test_app.py --max-line-length=100'
            }
        }

        stage('Test') {
            steps {
                echo 'Running automated tests...'

                sh '''
                    .venv/bin/python -m pytest -v \
                        --junitxml=report.xml \
                        --cov=app \
                        --cov-report=xml:coverage.xml
                '''
            }
        }

        stage('Quality') {
            steps {
                echo 'Checking Python code quality...'
        
                sh '''
                    .venv/bin/ruff check app.py test_app.py
                '''
            }
        }

        stage('Deploy') {
            when {
                expression {
                    def branchName = env.BRANCH_NAME ?: env.GIT_BRANCH ?: ''
                    return branchName.endsWith('main') && !env.CHANGE_ID
                }
            }

            steps {
                input message: 'Approve deployment?',
                      ok: 'Deploy'

                echo 'Deployment approved!'
                echo 'Deployment simulation completed.'
            }
        }
    }

    post {
        always {
            junit testResults: 'report.xml',
                  allowEmptyResults: true

            archiveArtifacts artifacts: 'coverage.xml',
                             allowEmptyArchive: true

            cleanWs()
        }
    }
}
