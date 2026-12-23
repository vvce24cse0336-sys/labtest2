pipeline{
  agent any

  stages{
    stage("1. Checkout source code from git repo..."){
      steps{
        checkout scm
      }
    }
    stage("2. Build and execute application"){
      steps{
        bat '"C:\\Users\\STUDENT\\AppData\\Local\\Programs\\Python\\Python313\\python.exe" app.py'
      }
    }

    stage("3. Checking stability"){
      steps{
        bat 'echo "Python file is successfully running!"'
      }
    }
  }
  post{
    success{
      echo 'SUCCESS! successfully executed CI/CD pipeline'
    }
    failure{
      echo 'FAILED! check the pythone code or webhook settings'
    }
  }
}

  
