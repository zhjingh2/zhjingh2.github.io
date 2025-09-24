pipeline {
    agent { docker 'python:3.5.1' }
    stages {
        stage('build') {
            steps {
                sh 'python --version'
		sh 'python --help'
            }
        }
    }
    post {
        always {
            mail to: '461413469@qq.com',
             subject: "Success Pipeline: ${currentBuild.fullDisplayName}",
             body: "EveryThing is OK with ${env.BUILD_URL}"
        }
    }
}
