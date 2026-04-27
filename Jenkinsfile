/*
This is a demo file. Please ensure that the burp-api-key is stored in Jenkins credentials.
Also, ensure that the BURP_ENTERPRISE_SERVER_URL, BURP_CORRELATION_ID, and BURP_FOLDER_ID parameters are configured accordingly.

For details, please refer to this article:
https://medium.com/@awaisakbarofficial/integrating-burp-suite-dast-with-jenkins-for-automated-security-in-ci-cd-pipelines-092569578090
*/

pipeline {
  agent any

  parameters {
    string(
      name: 'BURP_START_URL',
      defaultValue: 'https://ginandjuice.shop/',
      description: 'Target URL for Burp DAST scan'
    )
  }

  stages {
    stage("Burp DAST Scan") {
      steps {
        withCredentials([string(credentialsId: 'burp-api-key', variable: 'BURP_ENTERPRISE_API_KEY')]) {
          sh '''
            docker run --rm --pull=always \
              -u $(id -u) \
              -v ${WORKSPACE}:${WORKSPACE}:rw \
              -w ${WORKSPACE} \
              -e BURP_ENTERPRISE_SERVER_URL=https://yoursite.portswigger.cloud \
              -e BURP_ENTERPRISE_API_KEY=$BURP_ENTERPRISE_API_KEY \
              -e BURP_START_URL=${BURP_START_URL} \
              -e BURP_CORRELATION_ID="Jenkins-Scan" \
              -e BURP_FOLDER_ID=43 \
              public.ecr.aws/portswigger/enterprise-scan-container:latest
          '''
        }
      }
    }
  }

  post {
    always {
      junit testResults: 'burp_junit_report.xml',
            allowEmptyResults: true

      cleanWs()
    }
  }
}
