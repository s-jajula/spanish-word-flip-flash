pipeline {
    agent any

    options {
        ansiColor('xterm')
    }

    stages {
        stage('build') {
            agent {
                docker {
                    image 'node:22-bookworm-slim'
                    args '--platform linux/amd64'
                }
            }
            steps {
                sh 'npm ci'
                sh 'npm run build'
            }
        }

        stage('test') {
            parallel {
                stage('unit tests') {
                    agent {
                        docker {
                            image 'node:22-bookworm-slim'
                            args '--platform linux/amd64'
                        }
                    }
                    steps {
                        sh 'npm ci'
                        // Unit tests with Vitest
                        sh 'npx vitest run --reporter=verbose'
                    }
                }
                stage('integration tests') {
                    agent {
                        docker {
                            image 'mcr.microsoft.com/playwright:v1.54.2-jammy'
                            args '--platform linux/amd64'
                        }
                    }
                    steps {
                        sh 'npm ci'
                        // End-to-End tests with Playwright
                        sh 'npx playwright test'
                    }
                }

            }
        }

        stage('deploy') {
            agent {
                docker {
                    image 'node:22-bookworm-slim'
                    args '--platform linux/amd64'
                }
            }
            steps {
                // Mock deployment which does nothing
                echo 'Mock deployment was successful!'
            }
        }
        
        stage('e2e') {
                    agent {
                        docker {
                            image 'mcr.microsoft.com/playwright:v1.54.2-jammy'
                            args '--platform linux/amd64'
                        }
                    }
                    environment {
                        E2E_BASE_URL = 'https://spanish-cards.netlify.app/'
                    }
                    steps {
                        sh 'npm ci'
                        // End-to-End tests with Playwright
                        sh 'npx playwright test'
                    }
                    post {
                        always {
                            publishHTML([allowMissing: false, alwaysLinkToLastBuild: true, icon: '', keepAll: false, reportDir: 'reports-e2e/html/', reportFiles: 'index.html', reportName: 'Playwright HTML Report', reportTitles: '', useWrapperFileDirectory: true])
                            junit stdioRetention: 'ALL', testResults: 'reports-e2e/junit.xml'
                        }
                    }
                }
    }
}
