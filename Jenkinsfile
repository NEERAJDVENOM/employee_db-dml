pipeline {
    agent any

    environment {
        DB_HOST = 'employee.cb6e6aq6ueiq.ap-south-1.rds.amazonaws.com'
        DB_NAME = 'employee_db'
        DB_PORT = '5432'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Run DML Scripts') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'postgress-dev',
                        usernameVariable: 'DB_USER',
                        passwordVariable: 'DB_PASSWORD'
                    )
                ]) {

                    sh '''
                    echo "Starting DML execution..."

                    # Create tracking table if not exists
                    PGPASSWORD=$DB_PASSWORD psql \
                      -h $DB_HOST -p $DB_PORT -U $DB_USER -d $DB_NAME \
                      -c "CREATE TABLE IF NOT EXISTS dml_migration_history (id SERIAL PRIMARY KEY, filename TEXT UNIQUE, executed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP);"

                    # Loop through all SQL files in order
                    for file in $(ls dml/*.sql | sort); do

                        filename=$(basename "$file")

                        echo "Checking: $filename"

                        # check if already executed
                        EXISTS=$(PGPASSWORD=$DB_PASSWORD psql \
                          -h $DB_HOST -p $DB_PORT -U $DB_USER -d $DB_NAME \
                          -t -c "SELECT 1 FROM dml_migration_history WHERE filename='$filename';")

                        if [ "$EXISTS" = "1" ]; then
                            echo "$filename already executed. Skipping..."
                        else
                            echo "Executing $filename..."

                            PGPASSWORD=$DB_PASSWORD psql \
                              -h $DB_HOST -p $DB_PORT -U $DB_USER -d $DB_NAME \
                              -f "$file"

                            if [ $? -ne 0 ]; then
                                echo "FAILED: $filename"
                                exit 1
                            fi

                            PGPASSWORD=$DB_PASSWORD psql \
                              -h $DB_HOST -p $DB_PORT -U $DB_USER -d $DB_NAME \
                              -c "INSERT INTO dml_migration_history(filename) VALUES('$filename');"
                        fi

                    done

                    echo "All DML executed successfully"
                    '''
                }
            }
        }
    }

    post {
        success {
            echo "DML pipeline completed successfully"
        }

        failure {
            echo "DML pipeline failed"
        }
    }
}
