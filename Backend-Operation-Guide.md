# Operation Guide
The data flow within the backend services is integral for the application to function. When there are new attractions or competing companies or an update of prices in a new year, updating of data is also required for the MySQL database. Lastly, to ensure integrity of the database, you need backup and recoveries of your MySQL database in your dockerised environment.

## Data flow

1. Data Ingestion: Data will be pulled from external sources or manually keyed into your MySQL database.
2. Data Processing: The Python model application fetches this data to processes it and then apply your algorithms to generate predictions.
3. Data Output: The processed data and predictions are both stored back in the MySQL database and also exported to a data.json file for the frontend to call upon.

## Updating Data

1. Inserting New Data: You can use SQL commands to insert new data into the MySQL database.
2. Running the Model: You can trigger the Python application to run the data flow stated earlier to process the new data and predict the new ticket prices with the historial data of the ticket prices that you added in.

## Backup and Recovery

**1. Backup Strategy:**

Backups your MySQL database regularly to secure external storage.

- Manual Backup using mysqldump:
`docker exec mysql_db mysqldump -u root -proot_password sg_attractions > backup_sg_attractions_$(date +%Y%m%d).sql`

This will run mysqldump inside your MySQL container [mysql_db] and directs the output to a file on your host machine named with the current date. You can also opt to copy the entire MySQL data directory instead (This is not recommended copying files while the database is running can lead to an inconsistent state.)

- Automated Backup using DockerCompose:
`services:
  backup:
    image: mysql:5.7
    volumes:
      - ./backups:/backups
    command: >
      /bin/bash -c 'sleep 3600 && mysqldump -h mysql_db -u root -proot_password sg_attractions > /backups/backup_sg_attractions_$(date +\%Y\%m\%d).sql'
    depends_on:
      - mysql_db`
This creates a backup service in your docker-compose.yml that performs backups after waiting for an hour and then runs mysqldump. You can adjust the sleep duration and scheduling according to your needs.

**2. Recovery Procedure:**

You can restore data from backups in case of data loss with backup storage.

- Offsite Storage:

For enhanced security, store your backups in an offsite location. You can use cloud storage services like AWS S3, Google Cloud Storage. Also test your backups to ensure they are working correctly by restoring a backup to a test environment to validate the restore process.
