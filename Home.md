Welcome to the SqueakLanguageLearning wiki!


# How to open the app? 
Open workspace and execute `SLGApp open`.

# How is the app launched? 
* SLGApp calls the `open` method of creates a new instance of SLGHomePage. 
* SLGHomePage calls `initialize` method and creates the subpages that are reachable from here.
* 