pipeline {
    agent any

    options {
        timestamps()
    }

    environment {
        PYTHONPATH = "${WORKSPACE}/.deps"
        ZAP_API_URL = "http://zap:8090"
    }

    stages {
        stage('Build') {
            steps {
                echo 'Preparando la aplicación Flask'
                sh '''
                    python3 -m pip install --disable-pip-version-check \
                        --target .deps -r requirements.txt
                    python3 -m py_compile app.py
                '''
            }
        }

        stage('Test') {
            steps {
                echo 'Probando la ruta /hello'
                sh '''
                    python3 - <<'PY'
                    from app import app

                    client = app.test_client()
                    response = client.get("/hello?name=TEST")

                    assert response.status_code == 200
                    assert b"TEST" in response.data
                    print("Prueba correcta: /hello responde con TEST")
                    PY
                '''
            }
        }

        stage('Analyze') {
            steps {
                echo 'Analizando el código con SonarQube'
                script {
                    def scannerHome = tool 'SonarScanner'

                    withSonarQubeEnv('SonarQube-DSO') {
                        sh """
                            "${scannerHome}/bin/sonar-scanner" \
                              -Dsonar.projectKey=actividad322-flask-dso \
                              -Dsonar.projectName=Actividad322-Flask-DSO \
                              -Dsonar.sources=. \
                              -Dsonar.exclusions=.deps/**,reportes-seguridad/**,**/__pycache__/**
                        """
                    }
                }
            }
        }

        stage('Security Test') {
            steps {
                echo 'Analizando dependencias y ejecutando ZAP'
                sh 'mkdir -p reportes-seguridad'

                dependencyCheck(
                    odcInstallation: 'DependencyCheck',
                    additionalArguments: '--project "Actividad 3.2.2 Flask" --scan . --format ALL --out reportes-seguridad',
                    stopBuild: false
                )

                dependencyCheckPublisher(
                    pattern: 'reportes-seguridad/dependency-check-report.xml',
                    stopBuild: false
                )

                sh '''
                    set -e

                    PYTHONPATH="$WORKSPACE/.deps" nohup python3 app.py \
                        > app-zap.log 2>&1 &
                    APP_PID=$!
                    trap 'kill "$APP_PID" 2>/dev/null || true' EXIT

                    python3 - <<'PY'
                    import json
                    import os
                    import time
                    from urllib.parse import urlencode
                    from urllib.request import urlopen

                    zap = os.environ["ZAP_API_URL"]
                    target = (
                        "http://jenkins-docker:5000/hello"
                        "?name=%3Cscript%3Ealert(1)%3C%2Fscript%3E"
                    )

                    def call(path, **params):
                        query = urlencode(params)
                        url = f"{zap}{path}/?{query}"
                        with urlopen(url, timeout=60) as response:
                            return json.loads(response.read().decode())

                    for attempt in range(30):
                        try:
                            with urlopen(
                                "http://127.0.0.1:5000/hello?name=TEST",
                                timeout=2
                            ):
                                break
                        except Exception:
                            time.sleep(1)
                    else:
                        raise RuntimeError("La aplicación Flask no inició")

                    spider = call(
                        "/JSON/spider/action/scan",
                        url=target,
                        recurse="true"
                    )["scan"]

                    for _ in range(180):
                        status = int(call(
                            "/JSON/spider/view/status",
                            scanId=spider
                        )["status"])
                        if status >= 100:
                            break
                        time.sleep(2)

                    active = call(
                        "/JSON/ascan/action/scan",
                        url=target,
                        recurse="true",
                        inScopeOnly="false"
                    )["scan"]

                    for _ in range(300):
                        status = int(call(
                            "/JSON/ascan/view/status",
                            scanId=active
                        )["status"])
                        if status >= 100:
                            break
                        time.sleep(2)

                    alerts = call(
                        "/JSON/core/view/alerts",
                        baseurl="http://jenkins-docker:5000",
                        start="0",
                        count="1000"
                    )

                    with open(
                        "reportes-seguridad/zap-report.json",
                        "w",
                        encoding="utf-8"
                    ) as report:
                        json.dump(alerts, report, indent=2)

                    with urlopen(
                        f"{zap}/OTHER/core/other/htmlreport/",
                        timeout=60
                    ) as response:
                        with open(
                            "reportes-seguridad/zap-report.html",
                            "wb"
                        ) as report:
                            report.write(response.read())

                    print("Reporte de ZAP guardado")
                    PY
                '''
            }
        }

        stage('Deploy') {
            steps {
                echo 'Desplegando la aplicación para pruebas'
                sh '''
                    if [ -f app.pid ]; then
                        kill "$(cat app.pid)" 2>/dev/null || true
                    fi

                    PYTHONPATH="$WORKSPACE/.deps" nohup python3 app.py \
                        > app.log 2>&1 < /dev/null &
                    echo $! > app.pid

                    sleep 3
                    python3 - <<'PY'
                    from urllib.request import urlopen

                    with urlopen(
                        "http://127.0.0.1:5000/hello?name=TEST",
                        timeout=5
                    ) as response:
                        print("Aplicación desplegada:", response.status)
                    PY
                '''
            }
        }
    }

    post {
        always {
            archiveArtifacts(
                artifacts: 'reportes-seguridad/**, app.log, app-zap.log',
                allowEmptyArchive: true
            )
        }
        success {
            echo 'Pipeline completado correctamente'
        }
        failure {
            echo 'El pipeline terminó con errores; revisar la consola'
        }
    }
}
