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
