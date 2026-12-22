pipeline{
  agent any
    environment{
      REGISTRY="localhost:5000"
      IMAGE_NAME="student-demo-app"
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
          bat "python -m py_compile app.py"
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
    posts{
      success{
        echo "ci pipeline successful"
      }
    }
  }
