The level editor is becoming increasingly customizable.
The settings can be changed in a configuration file which can be opened from within the running level editor by clicking Edit > Settings.

The configuration file is a python script defining a dict called `settings`.
If your system is configured to execute python scripts instead of editing them you need to open the config file manually and change the command used to open the file. See the settings `command-open-settings-windows`, `command-open-settings-linux` or `command-open-settings-mac`.

The config file is called `settings.py`. If you have the [appdirs](https://pypi.python.org/pypi/appdirs/1.2.0) module installed the config file will be created in the system specific standard location. Otherwise it will be located in the directory `py/config` (relative to the level editor's root directory).
