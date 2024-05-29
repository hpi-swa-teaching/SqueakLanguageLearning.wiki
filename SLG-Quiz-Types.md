We have 4 different kinds of Quiz types, 
and you can call the features as shown below using different parameters:

### 1. Multiple Choice Quiz type

```smalltalk 
SLGMultipleChoice 
newMultipleChoiceWithDescription: 'Which colors are used for traffic light?'  
withQuestions: #('Red' 'Green' 'Pink')  "Here the answer list user can choose"
withAnswers: #(true true false)         "Its coresponding with the answer list, with this example Red and Green are true, and Pink is false"
withSingleChoice: false                 "to distinguish between multiple choices and true & false quiz"
on: SLGSubPage new openInWorld.         "where this feature will be positioned"
```
Preview from 
<p align="center">
<img width="450" alt="trueFalse" src="https://github.com/hpi-swa-teaching/SqueakLanguageLearning/assets/40808293/774656bc-d9ba-4c79-b59a-4786fc11b98a">
</p>


### 2. True and False Quiz type
This method are same as above, just `withSingleChoice: true` is different, since it should be a single choice(true or false)
```smalltalk 
SLGMultipleChoice 
newMultipleChoiceWithDescription: 'All multiples of 6 are also multiples of 3'  
withQuestions: #('true' 'false') 
withAnswers: #(true false) 
withSingleChoice: true 
on: SLGSubPage new openInWorld.
```
<p align="center">
<img width="450" alt="trueFalse_" src="https://github.com/hpi-swa-teaching/SqueakLanguageLearning/assets/40808293/19dce511-10f6-4e6b-813c-e971a312db1c">
</p>


### 3. Fill in the blanks Quiz type
```smalltalk 
SLGGapText 
newGapText: 'Everything in Squeak is xx'  "The sentence will be shown to the user"
with:'Everything in Squeak is Morph'.     "The answer sentence "
```
<p align="center">
<img width="450" alt="fillBlank" src="https://github.com/hpi-swa-teaching/SqueakLanguageLearning/assets/40808293/20aa1795-57d6-4b56-9922-0ee15694dcb7">
</p>

### 4. Drag abd Drop Quiz type
```smalltalk 
"On a progress"
```
