## Current status: inside EC2 instance ec2-user home, with a cron.
1. Install postgresql-client-10.
2. Add the cron job: `0 0 * * * /home/ec2-user/helpo/backup_local-base_aws.sh`

## Goal: do back-ups from helpo-api container using cron.
### Issues:
- Current base image incompatible with postgresql-client-10.
