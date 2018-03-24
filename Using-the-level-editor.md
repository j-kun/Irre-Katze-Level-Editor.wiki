When the level editor starts a new, empty level is opened. You can directly start editing this level.
Alternatively you can open an existing level with File > Open...
The default levels which come with the original game are located in the directory of the game in a subdirectory called `vorlagen`. Level files have the extension `.afg` I am assuming this is an abbreviation for the German word *Aufgabe* (task).


## Selecting Fields
To insert an object select one or multiple fields on which the object shall be inserted.

### Terminology
Sometimes I am talking about "selections" or "selected fields", sometimes I am talking about "cursors".
For each selected field there is exactly one cursor. If no fields are selected there are no cursors.
Adding a cursor means increasing the number of selected fields, removing a cursor means decreasing the number of selected fields. Moving a cursor means selecting a different field.

### Mouse
You can select a field with the mouse by clicking on it, optionally using the following modifiers:
- `Shift`: select a 1-dimensional range of fields
- `Shift+Control`: select a 2-dimensional range of fields
- `Control`: select multiple separate fields

### Keyboard
With the keyboard you can select a field or move the current selection using the arrow keys, optionally using the following modifiers:
- `Shift`: select a range of fields starting from the most recently selected field. This can be used to select lines.
- `Shift+Control`: select a range of fields starting from each selected field. This can be used to select areas.
- `Control`: [since v2.0.0] create (if not existing) or move (if existing) a virtual cursor which can be used to select several non-adjacent fields. When releasing the `Control` button the virtual cursor will be replaced by a new real cursor. If the virtual cursor was on a selected field no new cursor will be created but the real cursor on this field will become the last cursor. This behavior can be used to remove an earlier placed cursor with `Backspace`. You can cancel selecting a field with a virtual cursor by pressing `Escape` before releasing the `Control` button. <br>
[before 2.0.0] move the selection (the cursors, not the fields) as far as possible in that direction

[since v2.0.0] You can press `End` before using the arrow keys (with any of the modifiers) to move or extend the selection as far as possible in the specified direction. (Similar to an empty Excel sheet.) <br>
[before v2.0.0] `End` selects the end field (a field with the object `[` = `91`) if existing or the field in the bottom right corner.

[since v2.0.0] `Home` selects the field in the center. Actually, there is not one field in the center because the board has an even number of rows and columns. Therefore the top left field of these four center fields is selected. <br>
[before v2.0.0] `Home` selects the start field (a field with the object `0` = `48`) if existing or the field in the top left corner.


[new in v2.0.0] `Backspace` removes the last cursor.

`Escape` removes all cursors except for the last if there are several cursors or removes *the* cursor if there is just one. It has no effect if there are no cursors. [since v2.0.0] If there is a virtual cursor it instead removes the virtual cursor.

[new in v2.0.0] `Shift + Escape` behaves like `Escape` except that it removes all cursors except for the *first*.


## Inserting Objects
After selecting the fields where an object shall be inserted, insert the object by either clicking on the object in the menu at the top of the window or via the keyboard (see below).

The objects in the menu are divided into different categories:
- To Eat: 
Objects which the cat must eat in order to complete a level
- To Move: 
Objects which the cat must combine in order to complete a level.
The Objects which are created by combination of these objects are mostly in the category *Obstacles 2* (except for the full money bag which is in the category *To Eat*).
- Obstacles 1: 
Mostly objects which can fall on your head.
- Obstacles 2: 
Objects which do not fall.
- Other: 
Special objects like the start, end and empty field, explosives and some magical toys.

Below each object (in the menu) is a number or a symbol (you can switch which is displayed by pressing `F1` or `F2`. As long as you keep `F1` or `F2` pressed the corresponding numbers or symbols are also displayed on the field). These are the symbols which are written to the afg-file to remember the placed objects and their corresponding (Ascii-)codes. You can insert an object via the keyboard by simply typing the corresponding symbol or by pressing `Enter` + code + `Enter`.

## Deleting objects
After selecting the fields where the object shall be removed either insert an empty field (`!` = `33`) or press `Delete`.

## Moving Objects
This editor is intended to be used mainly via the keyboard. Therefore drag and drop is *not* implemented but it is possible to move the objects on the currently selected fields with the arrow keys using one of the two following modifieres:
* `Alt` swaps the fields. 
This is useful for moving an object *inside of* a wall.

* `Alt + Shift` [new in v2.0.0] moves the selected fields, overwriting the destination fields. Before overwriting the destination field, however, the object is saved in a buffer and restored when moving the field further. The buffer is cleared after changes (except for moving fields) or before moving fields other than those which have been moved the last time.
This is useful for moving an object *through* a wall.

Both methods are equivalent when moving objects across empty fields.

## Properties of the objects
> WARNING: these may be spoilers. An important part of the game is experimenting with the objects to learn how they behave.

Nevertheless you can't know every detail of every object by heart so for making the creation of levels easier it's very useful to have a hint which object has which properties.

### Movability Indicators in the Background
With View > Movability Indicators (`F3`) the objects in the menu get a background indicating how the objects behave.

The pattern gives information whether the objects can move due to gravity:
- Vertical Lines: The object can fall down.
- Horizontal Lines: The object can *not* move on it's own.

The color gives information whether the cat can move an object by pushing it:
- lime green: The object is movable.
- yellow green: The object is eatable.
- DarkOrange3: The object is *not* movable.
- red: The object will kill you if you try to touch it.
- blue: No information available.

### Status bar
At the bottom of the window is a status bar which on it's right gives you some information on the selected object.

### Tool tips
If you have [tool tips install](https://github.com/j-kun/Irre-Katze-Level-Editor#tool-tips)ed you get information on an object by hovering the cursor over the object in the menu at the top of the window.


## Changing the background
In the menu at the top of the window the three right most tabs can be used to change the background.
You need to select three different backgrounds, one for the border, one for fields which have been touched (which the cat has visited or which have been activated by falling objects or explosions) and one for untouched fields.

Although there is a default mapping which background is used for what, any background can be used for any of the field states by making a right click on the desired background in the menu.

You can set all three colors at once by typing `Enter` + `bg=<letter>` + `Enter` (where `<letter>` is a single lower case letter ranging from `a` to `q`).
If you do that the background for border fields will be set to `1<letter>`, the background for untouched fields to `2<letter>` and the background for touched field to `3<letter>`.

[New in v1.1.0] You can iterate all three colors at once by typing `Enter` + `bg++` + `Enter` or `Enter` + `bg--` + `Enter`.
You can repeat the last command by pressing `Control+R`. This is not only true for `bg++` and `bg--` but for any valid command you have executed last via the command line which opens when pressing `Enter`.

## Setting the author
Make a double click on the label `Author:` in the left part of the status bar at the bottom of the window. A dialog window will open where you can insert your name.

You can open the same dialog window by typing `Enter` + `author` + `Enter`.

You can set the author without opening the dialog window by typing `Enter` + `author=<name>` + `Enter`.


## Sanity Check
It is possible to run a sanity check with File > Check (`F12`).
The results are displayed in a frame on the right.

Red are errors which must be resolved.

Orange are warnings which should *not* be ignored but need not be resolved in all cases.

Please note that this check is *not* almighty. An absence of errors and warnings is *no* guarantee that the level is valid and solvable.

This check is run automatically when saving the level. <br>
[New in v1.2.0] You can disable the automatic execution of the sanity check in the [config file](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#sanity-check-related-settings).

## Providing a solution
Once you have finished the level you can record a solution which can be played in the original game (Helfer > Aufgabe lösen).

Click Edit > Solution or press `F11`.
If the level passes the sanity check the editor changes to the solution editor mode. 
You now have a different menu at the top of the window and a new frame at the right side which lists the step of the solution.

You can move the cat around with the arrow buttons in the menu or the arrow keys on your keyboard. Each time you press the button a new step is added to your solution.

I have *not* reimplemented the game logic therefore the only thing moving is the cat. The objects will not fall and it will not be detected if the cat would die.
This means also that jumps caused by helium or pipes must be inserted manually with the buttons in the menu or by typing `b` or `X` (which are the corresponding symbols for those objects, see section [Inserting Objects](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Home/_edit#inserting-objects)).

For a jump caused by smoking a pipe that's all the information that is needed. 
For a jump caused by stepping on a helium molecule a dialog opens asking for the number of fields which the cat flies upward.

You can delete the last step above the cursor by pressing `Backspace` and the next step below the cursor by pressing `Delete`. Alternatively you can use the buttons in the menu.

You can move the cursor at which step you currently are in the solution with `w`, `a`, `s`, `d` or by clicking between two steps in the frame on the right.

You can still change the [background](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Home/_edit#changing-the-background) or [author](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Home/_edit#setting-the-author) as described above.


## Notes
If you want to write down short comments like todo flags or why you have done something different than initially planned you can open the notes frame with View > Notes (F10).

If a level has notes attached the notes frame will be opened automatically when opening the level.

The notes are *not* visible in the game itself.
