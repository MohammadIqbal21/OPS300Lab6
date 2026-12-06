pipeline {
    agent { label 'kubectl' }
    stages {
        stage('Apply') {
            steps {
                sh 'kubectl apply -f deployment.yaml -f service.yaml'
            }
        }
        stage('Monitor') {
            steps {
                sh 'kubectl rollout status deployment/web --timeout=120s'
                sh 'kubectl get pods -o wide'
                sh 'kubectl get svc web'
            }
        }
    }
}
