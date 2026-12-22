pipeline{
  agent any
    environment{
      REGISTRY="localhost:5000"
      IMAGE_NAME="student-demo-app"
      PYTHON = "C://Users//HP//AppData//Local//Programs//Python//Python314//python.exe"
    }
    stages{
      stage("1.checkout"){
        steps{
          checkout scm
        }
      }
      stage("2.Application and build"){
        steps{
          echo "checking python application"
          bat '"C://Users//HP//AppData//Local//Programs//Python//Python314//python.exe" -m py_compile app.py'
        }
      }
      stage("3. build and tag"){
        steps{
          echo "build image"
          bat "docker build -t ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} -t ${REGISTRY}/${IMAGE_NAME}:latest ."
        }
      }
      stage("4.push image"){
        steps{
          echo "pushing image"
          bat "docker push ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}"
          bat "docker push ${REGISTRY}/${IMAGE_NAME}:latest."
        }
      }
    }
    post{
      success{
        echo "ci pipeline successful"
      }
    }
  }
