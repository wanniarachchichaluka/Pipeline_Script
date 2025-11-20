pipeline {
    agent none
    stages {
        stage('Non-Parallel Stage'){
            agent {
                        label "built-in"
                    }
            steps {
                        echo 'This stage will be executed first'
                    }
            }  
        stage('Run Tests') {
            parallel {
                stage('Test on Windows'){
                    agent {
                        label "Windows_Node"
                    }
                    steps {
                        echo "Task1 on Windows Agent"
                    }
                }
                stage('Test on Master'){
                    agent {
                        label "built-in"
                    }
                    steps {
                        echo "Task1 on Master"
                    }
                }
            }
        }
    }
}
