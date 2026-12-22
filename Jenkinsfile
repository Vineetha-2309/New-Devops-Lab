pipeline {
    agent { label 'agent-shared-4' }
    
    tools {
        jdk 'jdk27'
    }
    
    environment {
        APP_NAME = 'sre-lab'
        greetings = "Building.. ${env.JOB_NAME}"
        AWS_DEFAULT_REGION = 'ap-south-2'
        AWS_ACCESS_KEY_ID = credentials('user21-access-key')
        AWS_SECRET_ACCESS_KEY = credentials('user21-secret-key')
    }
    
    parameters {
        string(name: 'TARGET', defaultValue: 'dev', description: 'Environment Value')
        choice(name: 'LEVEL', choices: ['quick', 'full'], description: 'How much to run')
        booleanParam(name: 'Fail_on_purpose', defaultValue: false, description: 'Fail the build')
    }
    
    stages {
        stage('Always run') {
            steps {
                echo "Target is ${params.TARGET}, level is ${params.LEVEL}"
            }
        }
        
        stage('when full') {
            when {
                expression { params.LEVEL == 'full' }
            }
            steps {
                echo "Running the full set"
            }
        }
        
        stage('Host') {
            steps {
                sh 'hostname'
            }
        }
        
        stage('Versions') {
            steps {
                sh '''
                    git --version
                    docker --version
                    terraform --version
                    python3 --version
                '''
            }
        }
        
        stage('Environment') {
            steps {
                echo "${greetings}, build number ${env.BUILD_NUMBER}"
            }
        }
        
        stage('plan') {
            steps {
                
                sh '''
                cd terraform-ec2
                aws sts get-caller-identity
                terraform init
                terraform plan
                terraform apply -auto-approve -no-color
                '''
                
                }
            }
        }
} 