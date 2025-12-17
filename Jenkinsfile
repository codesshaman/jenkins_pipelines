pipeline {
    agent any

    stages {

        stage('Load .env') {
            steps {
                // Читаем файл .env и добавляем переменные в окружение
                script {
                    def envVars = readProperties file: '.env'
                    envVars.each { key, value ->
                        env."${key}" = value
                    }
                }
            }
        }

        stage('Use Variables') {
            steps {
                sh 'echo "DB_HOST is ${DB_HOST}"' // Пример использования переменной
            }
        }


        stage('Проверка соединения с репозиторием') {
            steps {
                sshagent(['corporate_repo_key']) {
                    sh 'git ls-remote git@gitlab.askona.ru:dp-data-platform/ASKONA_GP/dwh_db.git'
                }
            }
        }
        
        
        stage('Диагностика агента') {
            steps {
                script {
                    echo "Пользователь, под которым работает агент: ${System.getProperty('user.name')}"
                    echo "Домашняя директория агента: ${System.getProperty('user.home')}"
                    echo "Текущая рабочая директория (workspace): ${pwd()}"
                }
            }
        }

    }
}