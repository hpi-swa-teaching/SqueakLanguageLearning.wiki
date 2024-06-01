There are 4 different Task Types a lesson can consist of.

Each Task Type is split into Task and UI. The Task-Class handles all of the Logic behind a Task Type, while the UI-Class takes care of how to display a certain Task-Type.

Each Task-Type has
|Instance Variable|Location|Purpose|
|---|---|---|
|`taskDescription`|TaskUI class side|Telling User what to do|
|`question`|Task instance side|Additional Information, actual question in `MultipleChoice`|
|`status`|TaskUI instance side|Success or Failure|

These three parts have fixed positions on the TaskUI Morph. As well as the `Submit-Button` that is created in TaskUI.

When the `Submit-Button` is pressed, it calls `validate` on the TaskUI Instance, which then prepares all necessary information and passes it to the Task Instance, which actually validates the information.

Instance Variables in TaskUI classes, that just store information that came from corresponding Task class have the prefix `task`.

To create a Task, create an Instance of Task-Class first and then create an Instance of corresponding UI-Class with Task-Class Instance as a parameter.

# Multiple Choice

## Additional Parameter
- `answerOptions`: options from which the User can choose (Array)
- `answers`: telling which options are correct (true) and which are not (false) (Array)
## Creation
````
task := SLGMultipleChoiceTask 
newMultipleChoiceWithQuestion: 'Do you really like Squeak?'
withOptions: #('Yes' 'No' 'Maybe') 
withAnswers: #(true true false).
ui := SLGMultipleChoiceUI newMultipleChoiceUIwithTask: task
````
## Appearance
![image](https://github.com/hpi-swa-teaching/SqueakLanguageLearning/assets/130765617/42697b2e-3796-4493-89e6-f803d1fd2386)

# Single Choice
- inherits from `MultipleChoice`
- lets the User only choose from one option
- can easily be used to create **True-And-False**-Questions
- uses another constructor for creating the Toggle-Buttons, that allows an additional Parameter to change the behaviour of the buttons

## Creation
````
task := SLGSingleChoiceTask
newSingleChoiceWithQuestion: 'Do you like Squeak?'
withOptions: #('Yes' 'No' 'Maybe')
withAnswers: #(true false false).
ui := SLGSingleChoiceUI newSingleChoiceUIwithTask: task
````
## Appearance
![image](https://github.com/hpi-swa-teaching/SqueakLanguageLearning/assets/130765617/c933764e-96ca-460f-98cd-c7a6a3042e6b)

# Cloze
(*In German: "Lückentext"*)
## Additional Parameter
- `cloze`: a Text with gaps (String)
- `answer`: a Text with correctly filled gaps (String)
## Creation
````
task := SLGClozeTask
newClozeWithQuestion: ''
withCloze: 'Everything in Squeak is a xx.'
withAnswer: 'Everything in Squeak is a Morph.'.
ui := SLGClozeUI newClozeUIwithTask: task
````
## Appearance
![image](https://github.com/hpi-swa-teaching/SqueakLanguageLearning/assets/130765617/c5bdf43e-6ccd-49fa-9b5b-1ef32c0bd020)

# Drag-and-Drop
*In progress*