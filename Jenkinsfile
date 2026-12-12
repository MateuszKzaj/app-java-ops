pipeline {
    agent any

    tools {
        jdk 'Java'
    }

    environment {
        JAVA_HOME = tool 'Java'
    }

    stages {
        stage('Checkout') {
            steps {
                git url: 'https://github.com/MateuszKzaj/app-java-ops.git', branch: 'main'
                bat 'if exist kod_repo rmdir /s /q kod_repo && git clone https://github.com/MateuszKzaj/app-java.git kod_repo'
            }
        }

        stage('Compile') {
            steps {
                bat '''
                    if exist build rmdir /s /q build
                    mkdir build\\classes
                    dir /s /b kod_repo\\*.java > sources.txt
                    "%JAVA_HOME%\\bin\\javac" -d build\\classes @sources.txt
                '''
            }
        }

        stage('Prepare Manifest') {
            steps {
                bat 'echo Main-Class: Main > build\\MANIFEST.MF'
            }
        }

        stage('Package') {
            steps {
                bat '''
                    if not exist build\\jar mkdir build\\jar
                    "%JAVA_HOME%\\bin\\jar" cvmf build\\MANIFEST.MF build\\jar\\MyApplication.jar -C build\\classes .
                '''
            }
        }

        stage('Run') {
            steps {
                bat '"%JAVA_HOME%\\bin\\java" -jar build\\jar\\MyApplication.jar'
            }
        }
    }
}
