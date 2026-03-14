pipeline {
    agent any
    tools {
        maven 'mymaven'
    }
    stages {
        stage ('code') {
            steps {
                git 'https://github.com/sivam792/one.git'
            }
        }
        stage ('cqa') {
            steps {
                withSonarQubeEnv('sonar') {
                    sh '''
                    mvn sonar:sonar \
                    -Dsonar.projectKey=7879e4fc9ae25fdb482b3041a7681db6c965ae31 \
                    -Dsonar.host.url=http://3.138.190.116:9000 \
                    -Dsonar.login=08c4ddfc634e5bfef3216e66a01cdee21e520afc
                    '''
                }
            }
        }
        stage ('build&test') {
            steps {
                sh 'mvn clean package'
            }
        }
        stage ('artifact') {
            steps {
                nexusArtifactUploader artifacts: [[artifactId: 'myweb', classifier: '', file: 'target/myweb-8.6.9.war', type: 'war']], credentialsId: 'nexus', groupId: 'in.javahome', nexusUrl: '3.144.130.92:8081/', nexusVersion: 'nexus3', protocol: 'http', repository: 'myrepo', version: '8.6.9'
            }
        }
        stage ('deploy') {
            input {
                message 'can i deploy'
            }
            steps {
                deploy adapters: [tomcat9(alternativeDeploymentContext: '', credentialsId: 'tomcat', path: '', url: 'http://18.117.219.126:8080/')], contextPath: 'e-commerece', war: 'target/*.war'
            }
        }
    }
    post {
        always {
            echo 'this will be printed anyway'
        }
    }
}
