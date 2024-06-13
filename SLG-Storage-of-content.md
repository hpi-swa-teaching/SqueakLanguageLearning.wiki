The SLGDataAccessService class encapsulates the data access functionality required for creating tasks.


### How to add data for a new task?
For example, you want to add a new task for a Topic 'Classes'.

Navigate to SLGDataAccessService, choose createSubtopicsForClasses. 

Check whether a category for your task exists already in listOfSubtopics, if not - add it first.
Then navigate to the last task within chosen category and call a constructor for chosen type of task, fill it with required data.

