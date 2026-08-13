3 Containers

<insert diagram here>

1. Semaphore.Core : executes neural net models to generate and store predictions
2. Semaphore.API:  hosts a REST API to allow external systems to query for Semaphore data (ingested and generated)
3. Semaphore.Database: hosts the semaphore database to persist semaphore data

# 1. Semaphore.Core 

0. Source image as TensorFlow 2.13 
1. Python V.3.10
2. Activate environment 
3. Copy requirements.txt and install dependencies 
4. On run read host VM .env vars (environment in the yml file)
5. Copy Semaphore Source Code to container image
6. Port mapping to host network?
7. Volumes #Where are files going to live? How do we access them?
7.1. Where do we store log files? Do we pull them out? They should be persistent 
8. Install cronjob appropriately. Host machine or container?



# 2. Semaphore.API 


# 3. Semaphore.Database