User progress updates upon task completion. 

### Record of completed tasks
`SLGUserProgress` class handles the progress of a user. It provides methods such as `markTaskAsCompleted`, `updateScore`, `updateSubtopicScore` and `updateTopicScore` to manipulate the progress.


### Mechanism of updating score
The `checkResult` method within `SLGTaskView` triggers an event, which is handled by model classes. `SLGSubtopic` and `SLGTopic` observe `#taskCompleted`, verify completion, and trigger update of the view if needed.
