pipeline {
    agent any

    tools {
        maven 'maven 3.9.12'
    }
    environment {
        DOCKER_IMAGE = "demo-app"
        CONTAINER_NAME = "springboot-container"
        JAR_FILE_NAME = "app.jar"
        PORT = "8081"

        REMOTE_USER = "ec2-user"
        REMOTE_HOST = "13.54.15.203"

        REMOTE_DIR = "/home/ec2-user/deploy"
        SSH_CREDENTIANLS_ID = "ee76c51e-4f68-4fa2-aa47-d3b545a5a34f"
    }

    stages {
        stage('Git Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Maven Build') {
            steps {
                sh 'mvn clear package -DskipTests'
            }
        }

        stage('Prepare Jar') {
            steps {
                sh 'cp target/demo-0.0.1-SNAPSHIT.jar {JAR_FILE_NAME}'
            }
        }
        
    }
}
    