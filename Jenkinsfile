pipeline {
    agent any

    options {
        timestamps()
        timeout(time: 30, unit: 'MINUTES')
    }

    stages {
        stage('Build') {
            steps {
                echo 'Instalando dependencias de Flask'
                sh '''
                    rm -rf .deps reports-security
                    mkdir -p .deps reports-security
                    python3 -m pip install --disable-pip-version-check --target .deps -r requirements.txt
                    python3 -m py_compile app.py
                '''
            }
        }

        stage('Test') {
            steps {
                echo 'Probando la ruta /hello'
                sh '''
                    PYTHONPATH=.deps python3 -c 'from app import app; client = app.test_client(); r = client.get("/hello?name=TEST"); assert r.status_code == 200; assert b"TEST" in r.data; 
                    print("Ruta /hello OK")'
                '''
            }
        }

        stage('Analyze') {
            steps {
                script {
                    def scannerHome = tool 'SonarScanner'
                    withSonarQubeEnv('SonarQube-DSO') {
                        sh """
                            ${scannerHome}/bin/sonar-scanner \
                              -Dsonar.projectKey=actividad322-flask-dso \
                              -Dsonar.projectName=Actividad322-Flask-DSO \
                              -Dsonar.sources=app.py \
                              -Dsonar.python.version=3
                        """
                    }
                }

                dependencyCheck(
                    odcInstallation: 'DependencyCheck',
                    nvdCredentialsId: 'nvd-api-key',
                    additionalArguments: '--scan requirements.txt --format ALL --out reports-security/dependency-check'
                )

                dependencyCheckPublisher(
                    pattern: 'reports-security/dependency-check/dependency-check-report.xml'
                )
            }
        }

        stage('Deploy') {
            steps {
                echo 'Iniciando la aplicación para la prueba dinámica'
                sh '''
                    nohup env PYTHONPATH=.deps python3 app.py > app.log 2>&1 &
                    i=0
                    until python3 -c 'import urllib.request; urllib.request.urlopen("http://127.0.0.1:5000/hello?name=TEST", timeout=2)' ; do
                        i=$((i + 1))
                        if [ "$i" -ge 30 ]; then
                            cat app.log
                            echo "La aplicación no respondió"
                            exit 1
                        fi
                        sleep 2
                    done
                    echo "Aplicación disponible en el puerto 5000"
                '''
            }
        }

        stage('Security Test') {
            steps {
                echo 'Ejecutando análisis dinámico con OWASP ZAP'
                sh '''
python3 - <<'PY'
import json
import time
import urllib.parse
import urllib.request

zap = "http://zap:8090"
target = "http://jenkins-docker:5000/hello?name=TEST"

def api(path, params=None):
    query = urllib.parse.urlencode(params or {})
    url = zap + path + ("?" + query if query else "")
    with urllib.request.urlopen(url, timeout=30) as response:
        return response.read()

spider = json.loads(api("/JSON/spider/action/scan/", {"url": target}))
spider_id = spider["scan"]

while int(json.loads(api("/JSON/spider/view/status/", {"scanId": spider_id}))["status"]) < 100:
    time.sleep(3)

active = json.loads(api("/JSON/ascan/action/scan/", {"url": target}))
active_id = active["scan"]

while int(json.loads(api("/JSON/ascan/view/status/", {"scanId": active_id}))["status"]) < 100:
    time.sleep(5)

with open("reports-security/zap-report.html", "wb") as report:
    report.write(api("/OTHER/core/other/htmlreport/"))

with open("reports-security/zap-alerts.json", "wb") as alerts:
    alerts.write(api("/JSON/core/view/alerts/", {"baseurl": target}))

print("Análisis ZAP terminado; informes guardados en reports-security/")
PY
                '''
            }
        }
    }

    post {
        always {
            archiveArtifacts(
                artifacts: 'reports-security/**, app.log',
                allowEmptyArchive: true
            )
        }

        success {
            echo 'Pipeline completado correctamente'
        }

        failure {
            echo 'El pipeline terminó con errores; revisa Console Output'
        }
    }
}
