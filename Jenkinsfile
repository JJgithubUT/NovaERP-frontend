// Pipeline de construcción del frontend NovaERP (React 19 + Vite).
pipeline {
  agent any

  options {
    timestamps()
    timeout(time: 15, unit: 'MINUTES')
    disableConcurrentBuilds()
    buildDiscarder(logRotator(numToKeepStr: '15'))
  }

  stages {
    stage('Build frontend') {
      agent {
        docker {
          image 'node:22-slim'
          args '-e HOME=/tmp'
          reuseNode true
        }
      }
      steps {
        sh 'npm ci --no-audit --no-fund'
        sh 'npm run lint'
        sh 'npm run build'
      }
      post {
        success { archiveArtifacts artifacts: 'dist/**', fingerprint: true }
      }
    }
  }

  post {
    always { notificar(currentBuild.currentResult) }
    cleanup { cleanWs() }
  }
}

// ---------------------------------------------------------------------------
// Notificaciones de la Parte 3 de la práctica 1.4
//
// Slack: plugin "Slack Notification" (slackSend) al canal #devops-practica.
//
// Trello: si el último commit trae "trello:XXXXXXXX" (el código corto de la
// tarjeta, el de trello.com/c/XXXXXXXX), Jenkins comenta el resultado en la
// tarjeta. Mover la tarjeta lo hace Butler (Automatización de Trello) con la
// regla: comentario que contiene "BUILD EXITOSA" -> mover a "Completado".
//
// Un fallo al notificar nunca cambia el resultado de la build.
// ---------------------------------------------------------------------------
def notificar(String resultado) {
  def ok = resultado == 'SUCCESS'
  def titulo = ok ? '✅ BUILD EXITOSA' : '❌ BUILD FALLIDA'
  def detalle = "${env.JOB_NAME} #${env.BUILD_NUMBER} (${resultado})\n${env.BUILD_URL}"

  try {
    slackSend(channel: '#devops-practica',
              color: ok ? 'good' : 'danger',
              message: "*${titulo}*: ${detalle}")
  } catch (e) {
    echo "Slack no notificado: ${e}"
  }

  def tarjeta = tarjetaTrello(sh(script: 'git log -1 --pretty=%B', returnStdout: true))
  if (!tarjeta) {
    echo 'El commit no trae trello:XXXXXXXX; no se comenta en Trello.'
    return
  }
  try {
    withEnv(["CARD=${tarjeta}", "COMENTARIO=${titulo}: ${detalle}"]) {
      withCredentials([string(credentialsId: 'trello-key', variable: 'TKEY'),
                       string(credentialsId: 'trello-token', variable: 'TTOKEN')]) {
        sh '''curl -fsS -X POST "https://api.trello.com/1/cards/$CARD/actions/comments" \
                --data-urlencode "key=$TKEY" --data-urlencode "token=$TTOKEN" \
                --data-urlencode "text=$COMENTARIO" > /dev/null'''
      }
    }
    echo "Comentario publicado en la tarjeta ${tarjeta}."
  } catch (e) {
    echo "Trello no actualizado: ${e}"
  }
}

@NonCPS
def tarjetaTrello(String mensaje) {
  def m = mensaje =~ /trello:([A-Za-z0-9]{8})/
  return m.find() ? m.group(1) : null
}
