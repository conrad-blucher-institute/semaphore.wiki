# 4/4/2024 1st deployment (First move to production)
## Plan
NGNIX Initialization Plan

Deployment Plan:
1. Log into Semaphore-prod via Beto Estrada or Matthew Kastl's account
2. Switch over to Semaphore service account: `sudo su - sherlock-dev.svc`
3. Clone Semaphore Repository
4. Run deployment script for tag (TBD - Wednesday 4/3): `sudo bash ./tools/deploy.sh [tag]`
5. Read checksum value to determine if deployment was successful: `echo $?`

## Result