Welcome to the SqueakLanguageLearning wiki!


# How do I open the app?
In the Squeak-Menubar go to Apps -> SqueakLingo.
(Open the workspace and execute `SLGApp open`).

# How is the app launched? 
1. SLGApp calls the `open` method to create a new instance of SLGHomePage. 
2. SLGHomePage calls the `initialize` method, and creates buttons and the subpages that are reachable through buttons on this page.
3. Each button has a subpage as a instance variable, allowing it to display a subpage when a #mouseDown event is received. 