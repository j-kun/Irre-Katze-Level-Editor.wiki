# Using the level editor
When the level editor starts a new, empty level is opened. You can directly start editing this level.
Alternatively you can open an existing level with File > Open...
The default levels which come with the original game are located in the directory of the game in a subdirectory called `vorlagen`. Level files have the extension `.afg` I am assuming this is an abbreviation for the German word *Aufgabe* (task).


## Selecting Fields
To insert an object select one or multiple fields on which the object shall be inserted.

You can select a field with the mouse by clicking on it, optionally using the following modifiers:
- `Shift`: select a 1-dimensional range of fields
- `Shift+Control`: select a 2-dimensional range of fields
- `Control`: select multiple separate fields

With the keyboard you can select a field or move the current selection using the arrow keys, optionally using the following modifiers:
- `Shift`: select a range of fields starting from the most recently selected field
- `Shift+Control`: select a range of fields starting from each selected field
- `Control`: move the selection (the cursors, not the fields) as far as possible in that direction
