pipeline {
    agent any

    triggers {
        pollSCM('H/5 * * * *')
    }

    options {
        disableConcurrentBuilds()
        timestamps()
        timeout(time: 15, unit: 'MINUTES')
    }

    environment {
        // Isolated project so the pipeline never touches the local ci_app / ci_db stack.
        COMPOSE_PROJECT_NAME = 'proyecto-ci-pipeline'
        COMPOSE_FILE = 'docker-compose.yml:docker-compose.ci.yml'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                sh 'git log -1 --oneline'
            }
        }

        stage('Build') {
            steps {
                sh 'cp -n .env.example .env || true'
                sh 'docker compose version'
                sh 'docker compose build app db'
            }
        }

        stage('Test') {
            steps {
                sh '''
                    docker compose up -d --wait --wait-timeout 120 app db
                    docker compose ps
                    # Jenkins runs in its own container, so localhost is not the API:
                    # the requests run inside the app container on the Compose network.
                    docker compose exec -T app python -c "import urllib.request as u; print(u.urlopen('http://localhost:5000/').read().decode())"
                    docker compose exec -T app python -c "import json, urllib.request as u; r = u.Request('http://localhost:5000/mensajes', data=json.dumps({'texto': 'hola desde Jenkins'}).encode(), headers={'Content-Type': 'application/json'}); print(u.urlopen(r).read().decode())"
                    docker compose exec -T app python -c "import urllib.request as u; print(u.urlopen('http://localhost:5000/mensajes').read().decode())"
                    docker compose exec -T app python -c "import socket; print(socket.gethostbyname('db'))"
                    docker compose exec -T db psql -U usuario -d proyecto -P pager=off -c "SELECT COUNT(*) FROM mensajes;"
                    docker compose run --rm --no-deps --entrypoint python app -m py_compile app.py
                '''
            }
        }
    }

    post {
        failure {
            sh 'docker compose ps -a || true'
            sh 'docker compose logs --no-color app db || true'
        }
        always {
            sh 'docker compose down -v --remove-orphans || true'
        }
    }
}
