The level editor is becoming increasingly customizable.
The settings can be changed in a configuration file which can be opened from within the running level editor by clicking Edit > Settings.

The configuration file is a python script defining a dict called `settings`.
If your system is configured to execute python scripts instead of editing them you need to open the config file manually and change the command used to open the file. See the settings `command-open-settings-windows`, `command-open-settings-linux` or `command-open-settings-mac`.

The config file is called `settings.py`. If you have the [appdirs](https://pypi.python.org/pypi/appdirs/1.2.0) module installed the config file will be created in the system specific standard location. Otherwise it will be located in the directory `py/config` (relative to the level editor's root directory).

When the level editor starts it reads the settings dictionary from the config file (if existing) and adds all settings with their respective default values if they are not contained in the dictionary.
Before closing the program and before opening the config file the dictionary is written back to the config file (if `update-settings` is set to `True`).
When the config file should be written but it has been opened before a warning is displayed asking whether to overwrite the config file. If you choose "No" (the default) changes made by an external editor are preserved but changes possibly made in the level editor (like the save path) are discarded.
If you choose "Yes" changes made in the level editor are saved, overwriting changes which may have been written by the external editor.

This implies that when new settings are introduced they will automatically be added to your settings file (if `update-settings` is set to `True`) but when key of a setting is changed the outdated key will *not* be removed automatically. A non-existing setting does not cause any harm other than confusion and a waste of memory.

# Datatypes
There are settings of the following data types:
* bool: either `True` or `False`
* color: a string (in either single or double quotes) or `None`.
  If it is a string it can be a [hexadecimal representation](http://infohost.nmt.edu/tcc/help/pubs/tkinter/web/colors.html) or a predefined name. Some predefined names are shown [here](https://wiki.tcl.tk/37701), [this link](https://www.tcl.tk/man/tcl/TkCmd/colors.htm) provides a longer list with the corresponding RGB values.
  If it is `None` some value will be picked for you. Either a (system specific) default or the value of a related setting is inherited.
* width: an integer number of characters
* line width: an integer number of pixels
* [format string](https://docs.python.org/3.4/library/string.html#format-string-syntax): a string in which wildcards will be replaced using the [str.format](https://docs.python.org/3.4/library/stdtypes.html#str.format) function.
* separator: an arbitrary string which will be used to [join](https://docs.python.org/3.4/library/stdtypes.html#str.join) certain values
* path: a string representing the path to a file or a directory. On a Windows system a raw string is useful here.
* command: a tuple or list of strings with the command to be executed as first element and it's arguments following.
  This will be passed (after replacing wildcards) to the [subprocess module](https://docs.python.org/3/library/subprocess.html).

# Settings
Currently the following settings are supported (ordered alphabetically, as they are in the automatically created config file):

## Sanity Check Related Settings
* `check-after-save` [new in v1.2.0]
* `check-after-save-as` [new in v1.2.0]
* `check-after-save-copy` [new in v1.2.0]
* `check-and-ask-if-wrong-before-save` [new in v1.2.0]
* `check-and-ask-if-wrong-before-save-as` [new in v1.2.0]
* `check-and-ask-if-wrong-before-save-copy` [new in v1.2.0]
* `check-on-change-if-log-is-opened` [new in v2.0.0, previously `auto-trigger-sanity-check`]

## Colors
### Background Colors
* `color-background`
* `color-background-active`
* `color-background-command-entry`
* `color-background-notes`
* `color-background-selected`
* `color-background-solution-selection`

### Border/Highlight Ring Colors
* `color-border-highlight`
* `color-border-solution-selection`

### Foreground/Text Colors
* `color-text`
* `color-text-active`
* `color-text-command-entry`
* `color-text-entry`
* `color-text-log-error`
* `color-text-log-success`
* `color-text-log-warning`
* `color-text-notes`
* `color-text-selected`

* `color-text-solution-coordinate`
* `color-text-solution-coordinate-invalid`
* `color-text-solution-coordinate-invalid-selected`
* `color-text-solution-coordinate-selected`

## Commands to Open Settings
* `command-open-settings-linux`
* `command-open-settings-mac`
* `command-open-settings-windows`

## Cursor Appearance
* `cursor-is-overlay-text-background-color-dominant`
* `cursor-is-overlay-text-background-stipple-dominant`
* `cursor-is-overlay-text-color-dominant`

* `cursor-last-border-color`
* `cursor-last-border-width`
* `cursor-last-fill-color`
* `cursor-last-fill-stipple`

* `cursor-normal-border-color`
* `cursor-normal-border-width`
* `cursor-normal-fill-color`
* `cursor-normal-fill-stipple`

* `cursor-virtual-border-color`
* `cursor-virtual-border-width`
* `cursor-virtual-fill-color`
* `cursor-virtual-fill-stipple`

## Ribbon Tooltips
* `object-description-format`
* `object-description-property-format`
* `object-description-property-separator`

## Hints
* `overlay-text-background-color`
* `overlay-text-background-stipple`
* `overlay-text-color`

## Paths
* `path-export-directory`
* `path-export-filename`
* `path-open-directory`
* `path-open-filename`
* `path-save-directory`
* `path-save-filename`

## Statusbar
### Selection Information
* `statusbar-selection-info-format`
* `statusbar-selection-info-property-format`
* `statusbar-selection-info-property-separator`

* `statusbar-selection-info-tooltip-always`

* `statusbar-selection-info-tooltip-format`
* `statusbar-selection-info-tooltip-property-format`
* `statusbar-selection-info-tooltip-property-separator`

## Update Settings
* `update-settings` [since v1.0.0]

## View
* `view-movability-indicators` [since v1.0.0]
* `width-notes` [since v1.0.0]
* `width-selection-info` [since v1.0.0]


# Outdated Settings
The following settings are no longer supported and are ignored if they occur in a config file:

 * `auto-trigger-sanity-check` [v1.0.0&ndash;v2.0.0] <br>
   renamed to `check-on-change-if-log-is-opened`

 * `export-default-directory` [v1.0.0&ndash;v2.0.0] <br>
   renamed to `path-export-directory`
 * `export-default-filename` [v1.0.0&ndash;v2.0.0] <br>
   renamed to `path-export-filename`

 * `open-default-directory` [v1.0.0&ndash;v2.0.0] <br>
   renamed to `path-open-directory`
 * `open-default-filename` [v1.0.0&ndash;v2.0.0] <br>
   renamed to `path-open-filename`

 * `save-default-directory` [v1.0.0&ndash;v2.0.0] <br>
   renamed to `path-save-directory`
 * `save-default-filename` [v1.0.0&ndash;v2.0.0] <br>
   renamed to `path-save-filename`