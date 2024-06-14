
***
            
# Model Documentation
Information and unique requirements for each model
##  Magnolia
Began running on 

### Models:
* magnolia_12
   * Predicts 7 hours
* magnolia_transform_12
   * Uses the previous 7 hours made by magnolia_12 to predict the remaining 5 hours, thereby predicting a total of 12 hours

* magnolia_24
   * Predicts 19 hours
* magnolia_transform_24
   *  Uses the previous 19 hours made by magnolia_24 to predict the remaining 5 hours, thereby predicting a total of 24 hours

* magnolia_48
   * Predicts 43 hours
* magnolia_transform_48
   * Uses the previous 43 hours made by magnolia_12 to predict the remaining 5 hours, thereby predicting a total of 48 hours

Together, the magnolia and transform models predict water levels 48 hours into the future at Magnolia Beach, Texas.

### Requirements:
* The transform model must have an ofset of 1 minute after its corresponding magnolia mode. For example, magonlia_12 runs at 1:00. magnolia_transform_12 must run at 1:01, to ensure that it grabs the last datapoint magnolia_12 made.

Together, the magnolia and transform models predict water levels 48 hours into the future at Magnolia Beach, Texas. 
 
### Changes to model:
05/30/2024: We expanded the range of magnolia_transform_12. Initially, this model was missing two inputs. To address this issue, we consulted with the model creator to determine the best course of action, and it was decided to increase the range of inputs to resolve the issue.
  
##  Surge

##  Virginia

##  Inundation

##  MLP-OP

## Thermal Refuge
