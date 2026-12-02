pipeline {
    agent any

    environment {
        IMAGE = 'ayamaallem12345/convertisseur_temperature'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                sh 'git log -1'
            }
        }

        stage('Installation') {
            steps {
                sh '''
                    python3 -m venv venv
                    . venv/bin/activate
                    pip install -r requirements.txt
                '''
            }
        }

        stage('Tests unitaires') {
            steps {
                sh '''
                    . venv/bin/activate
                    pytest --junitxml=rapport.xml
                '''
            }
            post {
                always {
                    junit testResults: 'rapport.xml', allowEmptyResults: true
                }
            }
        }

        stage('Build image') {
            steps {
                sh '''
                    docker build -t "$IMAGE:$BUILD_NUMBER" -t "$IMAGE:latest" .
                '''
            }
        }

        stage("Test de l'image") {
            steps {
                sh '''
                    set -e
                    docker rm -f convertisseur-test >/dev/null 2>&1 || true
                    docker run -d --name convertisseur-test "$IMAGE:latest"
                    cleanup() {
                        docker rm -f convertisseur-test >/dev/null 2>&1 || true
                    }
                    trap cleanup EXIT

                    for i in $(seq 1 20); do
                        if docker exec convertisseur-test python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8501/_stcore/health', timeout=2)" >/dev/null 2>&1; then
                            echo "Application Streamlit opérationnelle"
                            exit 0
                        fi
                        sleep 2
                    done
                    docker logs convertisseur-test
                    exit 1
                '''
            }
            post {
                always {
                    sh 'docker rm -f convertisseur-test || true'
                }
            }
        }

        stage('Push Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_TOKEN'
                )]) {
                    sh '''
                        echo "$DOCKER_TOKEN" | docker login --username "$DOCKER_USER" --password-stdin
                        docker push "$IMAGE:$BUILD_NUMBER"
                        docker push "$IMAGE:latest"
                    '''
                }
            }
        }
    }

    post {
        always {
            sh 'docker logout || true'
        }
    }
}
