# 4/4/2024 1st deployment (First move to production)
## Plan
NGNIX Initialization Plan:
1. Log into Semaphore-prod via Beto Estrada or Matthew Kastl's account
2. Switch over to Semaphore service account: `sudo su - sherlock-dev.svc`
3. Copy (or use symbolic link) Semaphore NGINX conf file `docs/semaphore.conf` to `/etc/nginx/default.d` directory
4. Run `sudo nginx -t` to test the syntax of the new NGINX configuration file without actually applying the changes
5. Run `sudo service nginx reload` to apply the new Semaphore NGINX configuration without interrupting the active connections
6. Attempt to access new proxy-pass url locations (https://sherlock-prod.tamucc.edu/semaphore-api/)

Deployment Plan:
1. Log into Semaphore-prod via Beto Estrada or Matthew Kastl's account
2. Switch over to Semaphore service account: `sudo su - sherlock-dev.svc`
3. Clone Semaphore Repository
4. Run deployment script for tag (TBD - Wednesday 4/3): `sudo bash ./tools/deploy.sh [tag]`
5. Read checksum value to determine if deployment was successful: `echo $?`

## Result