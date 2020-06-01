## Current status: inside EC2 instance ec2-user home, with a cron.
1. Install postgresql-client-10.
2. Add the script:
```bash
#!/bin/bash
BACKUP_NAME=$(date -d "today" +"%Y%m%d%H%M").sql
PGPASSWORD="<<PASSWORD>>" /usr/bin/pg_dump -h localhost -U postgres -d db-helpo > $BACKUP_NAME
AWS_ACCESS_KEY_ID=<<ACCESS_KEY>> AWS_SECRET_ACCESS_KEY=<<SECRET_KEY>> aws s3 cp $BACKUP_NAME s3://helpo-backups/$BACKUP_NAME
rm $BACKUP_NAME
```
3. Add the cron job: `0 0 * * * ./home/ec2-user/backup.sh`

## Goal: do back-ups from helpo-api container using cron.
### Issues:
- Current base image incompatible with postgresql-client-10.
