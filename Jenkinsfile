pipeline{
	agent any
	tools{
		jdk 'java11'
		maven 'maven'
	}
	stages {
		stage('git-checkout'){
			steps {
				git branch: 'main', url: 'https://github.com/vikasmb14/Test-Manoj.git'
			}
		}
		stage('mvn compile'){
			steps{
				sh 'mvn compile'
			}
		}
		stage('build or package'){
			steps {
				sh 'mvn package'
			}
		}
	}
}
