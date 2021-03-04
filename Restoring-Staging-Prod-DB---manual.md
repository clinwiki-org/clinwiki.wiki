1. sftp into aact.clinwiki.org using ssh key as password
2. navigate to backup/production download most recent backup will look like clinwiki_db_2021_03_01.sql.gz 
3. SFTP into staging.clinwiki upload backup to /backup
4. SSH into staging.clinwiki
5. cd into backup folder and run restore.sh on your new backup file from step 2.
6. WIP - RUN second script to strip user wiki edits and apply those edits to seeded accounts ./clean_up.sh