# Server Baseline Handover

## Host worked on
- Hostname: ip-172-31-18-193
- Ubuntu version: Ubuntu 24.04.4 LTS 
- Kernel version: Linux 6.17.0-1007-aws

## Access context
- Username: akaate
- Home directory: /home/akaate
- Group membership: ...

## Working structure created
- Submission folder: /week01-submissions/akaate-linux-baseline/
- Personal working area: ~/week01-submissions/akaate-linux-baseline

## What the health-check script does
The script reports:
- timestamp - Fri May  8 16:00:01 UTC 2026
- hostname - ip-172-31-18-193
- uptime - 16:00:01 up 26 days, 14:28,  7 users,  load average: 0.00, 0.00, 0.00
- memory usage - Used-511  Free-121
- root filesystem usage- OK 71%
- SSH service state - OK
- cron service state -OK
- a warning if root filesystem usage is above 80 percent

## Where the evidence lives
- System baseline: evidence/system-info.txt
- Access context: evidence/users-and-groups.txt
- Permissions proof: evidence/permissions-proof.txt
- Service inspection: evidence/services-proof.txt
- Cron proof: evidence/cron-proof.txt
- Script output: evidence/health-check-output.txt

## Notes
- This work was completed under my own Linux account.
- I did not modify another student's files.
- The script is a simple first-pass operational check, not a full monitoring system.
