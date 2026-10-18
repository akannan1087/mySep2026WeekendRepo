pipeline {
    agent {
        label "Java-Agent"
    }
      tools {
        maven 'Maven3'
      }

    stages {
        stage('Checkout') {
            steps {
                 git branch: 'main', credentialsId: 'feabfecf-8ef8-4006-9f54-3442b86f2009', url: 'https://github.com/akannan1087/mySep2026WeekendRepo'
            }
        }
        
        stage ("Build") {
            steps {
                sh "mvn clean install -f MyWebApp/pom.xml"
            }
        }
        
        stage ("coverage") {
            steps {
               jacoco() 
            }
        }
        
        stage ("code analysis") {
            steps {
                    withSonarQubeEnv("SonarQube") {
                    sh "mvn clean package org.sonarsource.scanner.maven:sonar-maven-plugin:sonar -f MyWebApp/pom.xml"
                 }
            }
        }
        
        stage ("SAST Scan")  {
            steps {
                sh "trivy fs ."
            }
        }
        
        stage ("upload binar") {
            steps {
                    nexusArtifactUploader artifacts: [[artifactId: 'MyWebApp', classifier: '', file: 'MyWebApp/target/MyWebApp.war', type: 'war']], credentialsId: '36892b80-edb0-43f1-8051-9b686d93fd93', groupId: 'com.dept.app', nexusUrl: 'ec2-13-216-213-91.compute-1.amazonaws.com:8081', nexusVersion: 'nexus3', protocol: 'http', repository: 'maven-snapshots', version: '1.0-SNAPSHOT'
            }
        }
        
        stage ("DEV deploy") {
            steps {
                    deploy adapters: [tomcat9(alternativeDeploymentContext: '', credentialsId: 'c128dcc7-69a0-4a68-a70f-547823489411', path: '', url: 'http://ec2-100-52-241-152.compute-1.amazonaws.com:8080/')], contextPath: null, war: '**/*.war'
            }
        }
        
        stage ("DEV notify") {
            steps {
                    slackSend channel: 'sep-2026-weekend-batch', message: 'DEV Team - DEV Deployment is done, please start testing in DEV environment..'
            }
        }

        //CD pipeline starts

    stage ("DEV approve") {
        steps {
        echo "Taking approval from DEV Manager for QA Deployment"     
        timeout(time: 5, unit: 'DAYS') {
        input message: 'Do you approve QA Deployment?', submitter: 'admin, amanager@gmail.com,mgr2@gmail.com'
        }
       }
     }
     
     stage ('QA Deploy') {
        steps {
            deploy adapters: [tomcat9(alternativeDeploymentContext: '', credentialsId: 'c128dcc7-69a0-4a68-a70f-547823489411', path: '', url: 'http://ec2-100-52-241-152.compute-1.amazonaws.com:8080/')], contextPath: null, war: '**/*.war'
        }
     }
     
    stage ("QA notify") {
        steps {
        slackSend channel: 'sep-2026-weekend-batch,qa-testing-team', message: 'Hi Team - QA Deployment is done, please start QA testing in QA environment..'
      }
    }
    
    stage ("QA approve") {
        steps {
        echo "Taking approval from QA Manager for PROD Deployment"     
        timeout(time: 3, unit: 'DAYS') {
        input message: 'Do you approve PROD Deployment?', submitter: 'admin, amanager@gmail.com,mgr2@gmail.com'
        } 
      }
    }
    
     stage ('PROD Deploy') {
        steps {
            deploy adapters: [tomcat9(alternativeDeploymentContext: '', credentialsId: 'c128dcc7-69a0-4a68-a70f-547823489411', path: '', url: 'http://ec2-100-52-241-152.compute-1.amazonaws.com:8080/')], contextPath: null, war: '**/*.war'
       } 
     }
     
    stage ("PO notify") {
        steps {
        slackSend channel: 'sep-2026-weekend-batch,qa-testing-team,product-owners-teams', message: 'Hi Team - PROD Deployment is done, please start basic sanity testing in PROD environment before you inform end customers..'
       }
     }

    }
}
