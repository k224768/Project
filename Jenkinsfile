pipeline {
    agent any

    stages {
        stage('Build Module 1') {
            steps {
                sh 'cd module1 && ./build.sh'
            }
        }

        stage('Build Module 2') {
            steps {
                sh 'cd module2 && ./build.sh'
            }
        }

        stage('Integration Step') {
            steps {
                echo "Both Python modules executed successfully. Integration complete!"
            }
        }
    }
}
