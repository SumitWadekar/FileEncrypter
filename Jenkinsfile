pipeline {
agent any

```
stages {

    stage('Clone Repository') {
        steps {
            git 'https://github.com/Fazil711/File-Encrypter.git'
        }
    }

    stage('Build') {
        steps {
            sh '''
            echo "Building Java Project"
            javac -d build src/*.java
            '''
        }
    }

    stage('Test') {
        steps {
            sh '''
            echo "Running Tests"
            '''
        }
    }

    stage('Deploy') {
        steps {
            sh '''
            echo "Deploying Application"
            '''
        }
    }

}
```

}
