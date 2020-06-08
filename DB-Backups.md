# DB Backups

## Current status: inside EC2 instance ec2-user home, with a cron.

1. Install postgresql-client-10: 

```bash
sudo yum install -y https://download.postgresql.org/pub/repos/yum/10/redhat/rhel-latest-x86_64/postgresql10-libs-10.7-2PGDG.rhel7.x86_64.rpm
sudo yum install -y https://download.postgresql.org/pub/repos/yum/10/redhat/rhel-latest-x86_64/postgresql10-10.7-2PGDG.rhel7.x86_64.rpm
sudo yum install -y https://download.postgresql.org/pub/repos/yum/10/redhat/rhel-latest-x86_64/postgresql10-server-10.7-2PGDG.rhel7.x86_64.rpm
```

2. Add the cron job: `0 0 * * * /home/ec2-user/helpo/backup_local-base_aws.sh`

## Goal: do back-ups from helpo-api container using cron.

### Issues:

- Current base image incompatible with postgresql-client-10.

## Restore DB

1. Connect to your EC2 instance.

2. Download the backup from S3: `aws s3 cp s3://helpo-backups-staging/202006080240.tar 202006080240.tar`

3. Connect to PostgreSQL CLI: `psql --host=localhost --port=5432 --username=postgres`

4. Check databases: `\l`

5. Create new database: `CREATE DATABASE "restore-helpo";`

6. Exit psql: `\q`

7. Restore DB: `/usr/bin/pg_restore --host=localhost --port=5432 --username=postgres --dbname=restore-helpo --format=t 202006080240.tar`

8. Connect again to psql and select database: `\c restore-helpo`

9. Show tables: `\dt`
