The level editor is becoming increasingly customizable.
The settings can be changed in a configuration file which can be opened from within the running level editor by clicking Edit > Settings.

The configuration file is a python script defining a dict called `settings`.
If your system is configured to execute python scripts instead of editing them you need to open the config file manually and change the [command used to open the file](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#commands-to-open-settings). For example, if you want the config file to be opened in Notepad on a Windows system, set `command-open-settings-windows` to `('notepad', '{filepath}')`, if you want the config file to be opened in Gedit on a Linux system set `command-open-settings-linux` to `('gedit', '{filepath}')`.

The config file is called `settings.py`. If you have the [appdirs](https://pypi.python.org/pypi/appdirs/1.2.0) module installed the config file will be created in the system specific standard location. Otherwise it will be located in the directory `py/config` (relative to the level editor's root directory).

When the level editor starts it reads the settings dictionary from the config file (if existing) and adds all settings with their respective default values if they are not contained in the dictionary.
Before closing the program and before opening the config file the dictionary is written back to the config file (if `update-settings` is set to `True`).
When the config file should be written but it has been opened before a warning is displayed asking whether to overwrite the config file. If you choose "No" (the default) changes made by an external editor are preserved but changes possibly made in the level editor (like the save path) are discarded.
If you choose "Yes" changes made in the level editor are saved, overwriting changes which may have been written by the external editor.

This implies that when new settings are introduced they will automatically be added to your settings file (if `update-settings` is set to `True`) but when key of a setting is changed the outdated key will *not* be removed automatically. A non-existing setting does not cause any harm other than confusion and a waste of memory.


## Datatypes
There are settings of the following data types:
* **bool**: either `True` or `False`
* **color**: a string (in either single or double quotes) or `None`.
  If it is a string it can be a [hexadecimal representation](http://infohost.nmt.edu/tcc/help/pubs/tkinter/web/colors.html) or a predefined name. Some predefined names are shown [here](https://wiki.tcl.tk/37701), [this link](https://www.tcl.tk/man/tcl/TkCmd/colors.htm) provides a longer list with the corresponding RGB values.
  If it is `None` some value will be picked for you. Either a (system specific) default or the value of a related setting is inherited.
* **stipple**: a string representing a [Tkinter Bitmap](http://infohost.nmt.edu/tcc/help/pubs/tkinter/web/bitmaps.html) used to stipple a fill color. <br>
  Typically one of  `''` (solid color), `'gray75'`, `'gray50'`, `'gray25'`, `'gray12'`. <br>
  Technically `'error'`, `'hourglass'`, `'info'`, `'questhead'`, `'question'`, `'warning'` are also possible.
* **line width**: an integer number of pixels
* **width**: an integer number of characters
* **[format string](https://docs.python.org/3.4/library/string.html#format-string-syntax)**: a string in which wildcards will be replaced using the [str.format](https://docs.python.org/3.4/library/stdtypes.html#str.format) function.
* **separator string**: an arbitrary string which will be used to [join](https://docs.python.org/3.4/library/stdtypes.html#str.join) certain values
* **path**: a string specifying the complete path to a directory (including it's name). On a Windows system a raw string is useful here.
* **filename**: a string specifying the name of a file (without the path)
* **command**: a tuple or list of strings with the command to be executed as first element and it's arguments following.
  This will be passed (after replacing wildcards) to the [subprocess module](https://docs.python.org/3/library/subprocess.html).



## Settings
Currently the following settings are supported (ordered alphabetically, as they are in the automatically created config file):

### Sanity Check Related Settings
* `check-after-save` [new in v1.2.0]&emsp;[type: bool](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)
* `check-after-save-as` [new in v1.2.0]&emsp;[type: bool](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)
* `check-after-save-copy` [new in v1.2.0]&emsp;[type: bool](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)

* `check-and-ask-if-wrong-before-save` [new in v1.2.0]&emsp;[type: bool](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)
* `check-and-ask-if-wrong-before-save-as` [new in v1.2.0]&emsp;[type: bool](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)
* `check-and-ask-if-wrong-before-save-copy` [new in v1.2.0]&emsp;[type: bool](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)

* `check-on-change-if-log-is-opened` [new in v2.0.0, previously `auto-trigger-sanity-check`]&emsp;[type: bool](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)

### Colors
#### Background Colors
* `color-background` [new in v2.0.0]&emsp;[type: color](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)
* `color-background-active` [new in v2.0.0]&emsp;[type: color](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)
* `color-background-command-entry` [new in v2.0.0]&emsp;[type: color](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)
* `color-background-notes` [new in v2.0.0]&emsp;[type: color](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)
* `color-background-selected` [new in v2.0.0]&emsp;[type: color](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)
* `color-background-solution-selection` [new in v2.0.0]&emsp;[type: color](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)

#### Border/Highlight Ring Colors
* `color-border-highlight` [new in v2.0.0]&emsp;[type: color](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)
* `color-border-solution-selection` [new in v2.0.0]&emsp;[type: color](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)

#### Foreground/Text Colors
* `color-text` [new in v2.0.0]&emsp;[type: color](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)
* `color-text-active` [new in v2.0.0]&emsp;[type: color](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)
* `color-text-command-entry` [new in v2.0.0]&emsp;[type: color](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)
* `color-text-entry` [new in v2.0.0]&emsp;[type: color](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)
* `color-text-log-error` [new in v2.0.0]&emsp;[type: color](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)
* `color-text-log-success` [new in v2.0.0]&emsp;[type: color](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)
* `color-text-log-warning` [new in v2.0.0]&emsp;[type: color](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)
* `color-text-notes` [new in v2.0.0]&emsp;[type: color](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)
* `color-text-selected` [new in v2.0.0]&emsp;[type: color](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)

* `color-text-solution-coordinate` [new in v2.0.0]&emsp;[type: color](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)
* `color-text-solution-coordinate-invalid` [new in v2.0.0]&emsp;[type: color](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)
* `color-text-solution-coordinate-invalid-selected` [new in v2.0.0]&emsp;[type: color](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)
* `color-text-solution-coordinate-selected` [new in v2.0.0]&emsp;[type: color](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)

### Commands to Open Settings
There are different settings for different systems how to open the config file so that the same config file can easily be shared across different platforms.
In each of the arguments the wildcard `{filepath}` will be replaced by the path to the config file.
* `command-open-settings-linux` [new in v2.0.0]&emsp;[type: command](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)
* `command-open-settings-mac` [new in v2.0.0]&emsp;[type: command](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)
* `command-open-settings-windows` [new in v2.0.0]&emsp;[type: command](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)

### Cursor Appearance
#### Debug Output
When pressing `F4` the order of cursors is displayed (mainly for debugging). The following settings control whether in this case the settings for the cursors or the [`overlay-text`-settings](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#hints) should be in effect.
* `cursor-is-overlay-text-background-color-dominant` [new in v2.0.0]&emsp;[type: bool](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)
* `cursor-is-overlay-text-background-stipple-dominant` [new in v2.0.0]&emsp;[type: bool](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)
* `cursor-is-overlay-text-color-dominant` [new in v2.0.0]&emsp;[type: bool](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)

#### Last Cursor
The last cursor is of special importance, for example because it is the field where the selection is extended when pressing Shift + Arrow, it is the field where a new virtual cursor will start when pressing Control + Arrow and it is the selection which will remain when pressing Escape. Therefore it's appearance can be chosen independently of the other cursors.
* `cursor-last-border-color` [new in v2.0.0]&emsp;[type: color](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)
* `cursor-last-border-width` [new in v2.0.0]&emsp;[type: line width](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)
* `cursor-last-fill-color` [new in v2.0.0]&emsp;[type: color](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)
* `cursor-last-fill-stipple` [new in v2.0.0]&emsp;[type: stipple](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)

#### Normal Cursors
When several fields are selected these settings control the appearance of all cursors other than the most recently added cursor. If there is only one cursor it's appearance is controlled by the settings for the last cursor, not the following settings.
* `cursor-normal-border-color` [new in v2.0.0]&emsp;[type: color](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)
* `cursor-normal-border-width` [new in v2.0.0]&emsp;[type: line width](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)
* `cursor-normal-fill-color` [new in v2.0.0]&emsp;[type: color](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)
* `cursor-normal-fill-stipple` [new in v2.0.0]&emsp;[type: stipple](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)

#### Virtual Cursor
The virtual cursor is what appears when pressing `Control + Arrow`. It can be used to select non-adjacent fields.
* `cursor-virtual-border-color` [new in v2.0.0]&emsp;[type: color](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)
* `cursor-virtual-border-width` [new in v2.0.0]&emsp;[type: line width](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)
* `cursor-virtual-fill-color` [new in v2.0.0]&emsp;[type: color](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)
* `cursor-virtual-fill-stipple` [new in v2.0.0]&emsp;[type: stipple](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)

### Ribbon Tooltips
* `object-description-format` [new in v2.0.0]&emsp;[type: format string](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)
* `object-description-property-format` [new in v2.0.0]&emsp;[type: format string](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)
* `object-description-property-separator` [new in v2.0.0]&emsp;[type: separator string](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)

### Hints
When pressing `F1` or `F2` the object symbols or objects codes of all objects on the board are displayed.
The following settings control the appearance of these overlays.
* `overlay-text-background-color` [new in v2.0.0]&emsp;[type: color](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)
* `overlay-text-background-stipple` [new in v2.0.0]&emsp;[type: stipple](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)
* `overlay-text-color` [new in v2.0.0]&emsp;[type: color](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)

### Paths
* `path-export-directory` [new in v2.0.0, previously `export-default-directory`]&emsp;[type: path](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)
* `path-export-filename` [new in v2.0.0, previously `export-default-filename`]&emsp;[type: filename](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)

* `path-open-directory` [new in v2.0.0, previously `open-default-directory`]&emsp;[type: path](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)
* `path-open-filename` [new in v2.0.0, previously `open-default-filename`]&emsp;[type: filename](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)

* `path-save-directory` [new in v2.0.0, previously `save-default-directory`]&emsp;[type: path](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)
* `path-save-filename` [new in v2.0.0, previously `save-default-filename`]&emsp;[type: filename](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)

### Statusbar
#### Selection Information
* `statusbar-selection-info-format` [new in v2.0.0]&emsp;[type: format string](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)
* `statusbar-selection-info-property-format` [new in v2.0.0]&emsp;[type: format string](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)
* `statusbar-selection-info-property-separator` [new in v2.0.0]&emsp;[type: separator string](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)

#### Selection Information Tooltip
* `statusbar-selection-info-tooltip-always` [new in v2.0.0]&emsp;[type: bool](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes) <br>
   `True`: If at least one field is selected and the cursor hovers over the selection information on the right side of the statusbar the corresponding tooltip is always displayed. <br>
   `False`: The tooltip is displayed only if there is not enough space in the statusbar to show the entire selection information.
* `statusbar-selection-info-tooltip-format` [new in v2.0.0]&emsp;[type: format string](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)
* `statusbar-selection-info-tooltip-property-format` [new in v2.0.0]&emsp;[type: format string](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)
* `statusbar-selection-info-tooltip-property-separator` [new in v2.0.0]&emsp;[type: separator string](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)

### Update Settings
* `update-settings` [since v1.0.0]&emsp;[type: bool](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)

### View
* `view-movability-indicators` [since v1.0.0]&emsp;[type: bool](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)
* `width-notes` [since v1.0.0]&emsp;[type: width](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)
* `width-statusbar-author` [since v2.0.0]&emsp;[type: width](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)<br>
   the number of characters the author name may be long until it is truncated
* `width-statusbar-selection-info` [since v2.0.0, previously `width-selection-info`]&emsp;[type: width](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes)<br>
   the number of characters the properties description of the selected object may be long until it is truncated


## Outdated Settings
The following settings are no longer supported and are ignored if they occur in a config file:

 * `auto-trigger-sanity-check` [v1.0.0&ndash;v2.0.0]&emsp;[type: bool](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes) <br>
   renamed to `check-on-change-if-log-is-opened`

 * `export-default-directory` [v1.0.0&ndash;v2.0.0]&emsp;[type: path](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes) <br>
   renamed to `path-export-directory`
 * `export-default-filename` [v1.0.0&ndash;v2.0.0]&emsp;[type: filename](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes) <br>
   renamed to `path-export-filename`

 * `open-default-directory` [v1.0.0&ndash;v2.0.0]&emsp;[type: path](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes) <br>
   renamed to `path-open-directory`
 * `open-default-filename` [v1.0.0&ndash;v2.0.0]&emsp;[type: filename](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes) <br>
   renamed to `path-open-filename`

 * `save-default-directory` [v1.0.0&ndash;v2.0.0]&emsp;[type: path](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes) <br>
   renamed to `path-save-directory`
 * `save-default-filename` [v1.0.0&ndash;v2.0.0]&emsp;[type: filename](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes) <br>
   renamed to `path-save-filename`

* `width-selection-info` [v1.0.0&ndash;v2.0.0]&emsp;[type: width](https://github.com/j-kun/Irre-Katze-Level-Editor/wiki/Settings#datatypes) <br>
   renamed to `width-statusbar-selection-info`