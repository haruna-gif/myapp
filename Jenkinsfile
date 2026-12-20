def gv

pipeline {
    agent any
   parameters {
    choice(name: 'VERSION', choices: ['0.0.1', '0.0.2', '0.0.3'], description: 'Select Version')
    booleanParam(name: 'execute', defaultValue: true, description: 'Dont wanna do')
    string(name: 'ENV', defaultValue: 'dev', description: 'which environment? dev or prod')
    }
    stages {
        stage('init') {
            steps {
                script {
                    gv = load "script.groovy"
                }
            }
        }
        stage('Build') {
            steps {
                script {
                    env.NEW = input message: "where to build?", ok: "Yes", parameters: [choice(name: 'ONE', choices: ['ogun', 'lagos', 'Akure'], description: '')]
                    
                    gv.build()
                    echo "Building in ${NEW}"
                }
            }
        }
         stage('Test') {
            steps {
                script {
                    gv.test()
                }
            }
        }
        stage('Seehow') {
            environment {
               AWS_ACCESS_KEY_ID = credentials('Jenkins_aws_access_key_id')
               AWS_SECRET_ACCESS_KEY = credentials('Jenkins_aws_secret_access_key')
            }
            steps {
                script {
                   echo 'seehow docker image...'
                   sh 'kubectl create deployment nginx-deployment --image=nginx'
                }
            }
        }
         stage('Deploy') {
            steps {
                script {
                    def dockerCmd = "bash ./server-cmd.sh"
                    sshagent(credentials: ['ec2_Keys'], executable: '') {
                        sh "scp server-cmd.sh ec2-user@13.60.191.35:/home/ec2-user"
                        sh "scp docker-compose.yaml ec2-user@13.60.191.35:/home/ec2-user"
                        sh "ssh -o StrictHostKeyChecking=no ec2-user@13.60.191.35 ${dockerCmd}"
                    }
                }
            }
        }
        stage('Docker') {
            when {
                expression {
                    params.execute
                }
            }
            steps {
                script {
                    gv.docker()
                }
            }
        }
    }
}
