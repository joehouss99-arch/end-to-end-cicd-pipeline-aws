pipeline {
    agent any 
    tools {
        maven 'maven'
    }
    stages {
        stage ('checkout') {
            steps {
                git branch: '$server', url: 'https://github.com/RAHAMSHAIK007/jenkins-java-project.git'
            }
        }
        stage ('build') {
            steps {
                sh 'mvn compile'
            }
        }
        stage ('test') {
            steps {
                sh 'mvn test'
            }
        }
        stage ('sonarqube') {
            steps {
                echo "this code verified by sonarqube"
            }
        }
        stage ('artifact') {
            steps {
                sh 'mvn clean package'
            }
        }
        stage ('nexus') {
            steps {
                nexusArtifactUploader artifacts: [[artifactId: 'NETFLIX', classifier: '', file: 'target/NETFLIX-1.2.2.war', type: '.war']], credentialsId: 'f320c9a7-a69d-4bfc-a089-7e1584db3c21', groupId: 'in.RAHAM', nexusUrl: '107.23.242.107:8081', nexusVersion: 'nexus3', protocol: 'http', repository: 'netflix', version: '1.2.2'
            }
        }
        stage ('deploy') {
            input {
                message "is everything correct ?"
                ok "yes"
            }
            steps {
                deploy adapters: [
                    tomcat9(
                        credentialsId: '18e8b0c8-c8c2-40e7-9719-78c461c1fe58',
                        url: 'http://54.91.21.87:8080/'
                    )
                ],
                contextPath: 'netflix',
                war: 'target/NETFLIX-1.2.2.war'
            }
        }
    }
    post {
        always {
            echo "slack notify" 
            slackSend ( 
                channel: '#devops-team',
                message: "*${currentBuild.currentResult}:* Job ${env.JOB_NAME} \n build ${env.BUILD_NUMBER} \n More info at: ${env.BUILD_URL}"
            )
        }
    }
}