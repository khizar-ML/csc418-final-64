pipeline {
    agent any
    options { disableConcurrentBuilds() }
    triggers { pollSCM('* * * * *') }
    environment {
        APP = 'shopcalc-64'
        PATH = "/usr/local/bin:${env.PATH}"
        REG_NO = 'FA23-BSE-064'
    }
    stages {
        stage('Build') { steps { sh 'mvn -B clean compile' } }
        stage('Test') {
            steps { sh 'mvn -B test' }
            post { always { junit 'target/surefire-reports/*.xml' } }
        }
        stage('Package') {
            steps {
                sh 'mvn -B package -DskipTests'
                archiveArtifacts artifacts: 'target/shopcalc.jar', fingerprint: true
            }
        }
        stage('Image') {
            steps { sh 'docker build -t "$APP:$BUILD_NUMBER" .' }
        }
        stage('Approve') {
            steps {
                timeout(time: 10, unit: 'MINUTES') {
                    input message: "Deploy build #${env.BUILD_NUMBER} on port 8064?"
                }
            }
        }
        stage('Deploy') {
            steps {
                sh '''
                    if docker container inspect "$APP" >/dev/null 2>&1; then
                        docker rm -f "$APP"
                    fi
                    docker run -d --label build="$BUILD_NUMBER" --restart unless-stopped --name "$APP" -e REG_NO -p 8064:8080 "$APP:$BUILD_NUMBER"
                '''
            }
        }
        stage('Smoke test') {
            steps {
                sh '''
                    set -eu
                    base=http://localhost:8064
                    for i in $(seq 1 20); do curl -fsS --max-time 2 "$base/health" && break; sleep 1; done
                    curl -fsS --max-time 3 "$base/health"
                    test "$(curl -fsS "$base/score?x=5")" = 27
                    test "$(curl -fsS "$base/score?x=-5")" = -3
                    echo "Both scores passed"
                '''
            }
        }
    }
    post {
        success { echo 'Deployment and both score checks passed.' }
        failure { echo 'Pipeline failed. Inspect the failed stage and running image.' }
        aborted { echo 'Build cancelled or approval timed out.' }
        cleanup {
            sh '''
                for tag in $(docker images "$APP" --format '{{.Repository}}:{{.Tag}}'); do
                    if [ -z "$(docker ps -aq --filter ancestor="$tag")" ]; then
                        docker image rm "$tag" || true
                    fi
                done
            '''
        }
    }
}
