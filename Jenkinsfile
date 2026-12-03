
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Sur-dev15/Java-Demo.git'
            }
        }

        stage('Build') {
            steps {
                sh '''
                    export JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto.x86_64
                    export PATH=$JAVA_HOME/bin:$PATH

                    echo "Java Version:"
                    java -version

                    echo "Maven Version:"
                    mvn -version

                    mvn clean package
                '''
            }
        }

        stage('Check Artifact') {
            steps {
                sh 'ls -lh target/'
            }
        }
    }
}
