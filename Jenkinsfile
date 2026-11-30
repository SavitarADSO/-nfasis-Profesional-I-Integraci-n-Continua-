pipeline {
    agent any

    options {
        disableConcurrentBuilds()
        timestamps()
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                sh 'cp -n .env.example .env || true'
                sh 'docker compose build app db'
            }
        }

        stage('Test') {
            steps {
                sh '''
                    docker compose up -d app db
                    for i in $(seq 1 30); do
                        if curl -sf http://localhost:5000/ >/dev/null; then break; fi
                        sleep 2
                    done
                    curl -fsS http://localhost:5000/
                    curl -fsS -X POST http://localhost:5000/mensajes \
                        -H "Content-Type: application/json" \
                        -d '{"texto":"hola desde Jenkins"}'
                    curl -fsS http://localhost:5000/mensajes
                    docker compose exec app python -c "import socket; print(socket.gethostbyname('db'))"
                    docker compose exec db psql -U usuario -d proyecto -c "SELECT COUNT(*) FROM mensajes;"
                    docker compose run --rm --no-deps --entrypoint python app -m py_compile app.py
                '''
            }
        }
    }

    post {
        always {
            sh 'docker compose down -v'
        }
    }
}
