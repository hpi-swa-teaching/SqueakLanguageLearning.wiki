User progress updates upon task completion. 

### Record of completed tasks
`SLGUserProgress` class handles the storage of progress of a user. It has methods such as `markTaskAsCompleted`, `updateScore`, `updateSubtopicScore` and `updateTopicScore` to manipulate the progress.

The `checkResult` method within `SLGTaskView` triggers an event, which is handled by model classes. `SLGSubtopic` and `SLGTopic` observe `#taskCompleted`, verify completion, and trigger update of the view if needed.
