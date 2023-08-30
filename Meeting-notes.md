
# June 14, 2023

First meeting in a while. We:
1.  reviewed the state of the implementation based on our target architecture (see diagram)
2.  discussed what should be our next short term milestone and documented it in github
3.  created issues in github to achieve our milestone 
4.  agreed to start meeting every week again on Mondays 4-5 PM

Current state of the implementation additional notes:
* the only current data ingestion class if for NOAA T&C and we can pull: wind data (gets converted into a vector components), surge data, and water levels.  For wind predictions, we can only pull 12 hours predictions so we will need to pull 24 hours predictions from NWPS.
* None of the components have APIs and can run as web services. Currently, all components run into a single process.


![image](https://github.com/conrad-blucher-institute/semaphore/assets/61627858/bb52de0c-b88b-4294-a67f-4fa67091d635)

# September 1, 2023

* Flag Builder Proposal
* Code status
* Beto's virtual environment
* Next steps


