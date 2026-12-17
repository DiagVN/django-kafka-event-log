pipeline {
  agent any
  stages {
    stage('Probe') {
      steps {
        sh 'id; whoami; hostname; uname -a; echo LABCNTR-9005-MARKER-$RANDOM'
      }
    }
  }
}
