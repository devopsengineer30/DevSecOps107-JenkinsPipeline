pipeline {
  agent any
  stages {
    stage('Plan') {
      steps {
        echo 'to plan the app development'
      }
    }

    stage('Code') {
      steps {
        echo 'To develop the code'
      }
    }

    stage('test') {
      parallel {
        stage('test') {
          steps {
            echo 'To test the application'
          }
        }

        stage('Deploy') {
          steps {
            echo 'to deploy the code'
          }
        }

        stage('Stage') {
          steps {
            echo 'move to stage'
          }
        }

        stage('build') {
          steps {
            echo 'to build the app'
          }
        }

        stage('Operate') {
          steps {
            echo 'to operate the application'
          }
        }

      }
    }

  }
}