This page documents common errors for Semaphore developers. Make sure that the most recent error fix is inserted at the beginning of the list.

## ModuleNotFoundError: No module named *ingestion class name* in DI_Classes
This error commonly occurs when unit testing. This error appears because Python is unable to find the file you are attempting to test. 

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/4824b7c5-a45c-4582-b077-b84f0d522bc1/95d88370-aa92-4339-889a-1fb7d34e7e87/image.png)

Fix: This command makes it easier for python to find the file being tested
`import sys`
`sys.path.append('/app/src')`
* Make sure you are testing inside the container 

## Bad Minute Crontab
This error usually occurs when initializing a new crontab. 

Fix:
* Ensure there are no spaces in between the commands. 
* Always keep a space at the end of the crontab

## 