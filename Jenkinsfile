@Library('Mini-Project') _
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps { checkoutRepo() }
        }

        stage('Lint') {
            steps { runLint() }
        }

        stage('Build Docker') {
            steps {
                script {
                    IMAGE_TAG = buildDocker("hemanth808/flask-portfolio")
                }
            }
        }

        stage('Push Docker') {
            steps { pushDocker(IMAGE_TAG) }
        }
    }

//     post {
//     success {
//         script {
//             def slack = new org.company.utils.Slack(this)
//             slack.notifySuccess(env.JOB_NAME, env.BUILD_NUMBER)
//         }
//     }
//     failure {
//         script {
//             def slack = new org.company.utils.Slack(this)
//             slack.notifyFailure(env.JOB_NAME, env.BUILD_NUMBER)
//         }
//     }
// }

}
