pipeline {
	agent any
	
	environment {
		IMAGE_NAME = "flask-app"
		CONTAINER_NAME = "flask-container"
	}
	
	stages {
		stage('Checkout'){
			steps {
				git branch 'feature', url: 'https://github.com/Tacco98/repo1.git'
			}
		}
		stage('Docker build') {
			steps {
				sh "docker build -t ${IMAGE_NAME} ."
			}
		}
		stage('Run Container') {
			steps {
				sh """
				docker run -d -p 5000:5000 \
				--name ${CONTAINER_NAME} \
				${IMAGE_NAME}
				"""
			}
		}
	}
}
