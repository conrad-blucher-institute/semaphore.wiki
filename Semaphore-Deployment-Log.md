# 4/4/2024 1st deployment (First move to production)
## Plan

NGNIX Initialization:
1. Log into Semaphore-prod: `ssh <username>.admin@sherlock-prod.tamucc.edu`
2. Switch over to Semaphore service account: `sudo su - sherlock-dev.svc`
_**//FT: is the service account on prod really called sherlock-dev?**_
3. Copy (or use symbolic link) Semaphore NGINX conf file `docs/semaphore.conf` to `/etc/nginx/default.d` directory $${\color{red}(Please\space pick\space one\space from\space COPY\space or\space use\space SYMBOLIC\space LINK. Make\space sure\space to\space check\space proper\space owner\space and\space permission)
}$$
4. Run `sudo nginx -t` to test the syntax of the new NGINX configuration file without actually applying the changes
5. Run `sudo service nginx reload` to apply the new Semaphore NGINX configuration without interrupting the active connections
6. Attempt to access new proxy-pass url locations (https://sherlock-prod.tamucc.edu/semaphore-api/)
_**//FT: what is the expected outcome here given that the API container will not have been deployed yet?**_

Deployment:
1. Log into Semaphore-prod: `ssh <username>.admin@sherlock-prod.tamucc.edu`
2. Switch over to Semaphore service account: `sudo su - sherlock-dev.svc`
3. Clone Semaphore Repository $${\color{red}(Paste\space the\space clone\space command\space here)}$$
4. Run deployment script for tag (TBD - Wednesday 4/3): `sudo bash ./tools/deploy.sh [tag]`
5. Read checksum value to determine if deployment was successful: `echo $?`

## Result