# Coding Standards by SqueakLanguageLearning Team

## Code
1. **Method Construction**:<br>
Methodname with parameters <br>
Commentary (if neccessary)<br>
Empty line<br>
Local Variables<br>
Methodcode<br>

1. Always using prefix a/an for parameters, e.g. `aSymbol`, `anOrderedCollection`<br>

2. No dot at the end of the last line of a method

3. Space before return

4. Spaces when using points: `1 @ 2`

5. Using `asPoint` when a x and y of a point are the same, e.g. `1 asPoint` instead of `1 @ 1`

6.  Empty line between `super` and actual code:<br>
    `super initialize.`<br><br>
    `code ...`<br>

## Commit-Messages
`[User Story Title]: (<type>)<description>`

**User Story Title**:
- When refactoring code that is not bound to a currently processed User Story, use `Refactoring` as User Story title
- Use acronym for long User Story title (?)

**Types**:
- feature
- fix bug
- styling/GUI
- documentation
- test
- refactoring

e.g. `[Menubar to support subpages within the app]: (feature) adding a menu button, opening empty menu page when clicking button`




