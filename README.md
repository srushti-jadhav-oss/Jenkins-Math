pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Building Mathematical Project'
            }
        }

        stage('Run Program') {
            steps {
                bat '''
                python -c "a=20; b=10; print('Addition:',a+b); print('Subtraction:',a-b); print('Multiplication:',a*b); print('Division:',a/b)"
                '''
            }
        }
    }
}
