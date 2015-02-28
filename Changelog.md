# Version 1.1.0.21 (2015-02-28)
* Improved error messages in the plugin window when trying to use a feature that has been disabled in the settings window.
* Fixed an error that would cause the dependency check to not take plugins in the game plugin folder into account.

# Version 1.1.0.19 (2015-02-24)
* Enabled the dependency check. You might have to go into the settings panel in order to enable the feature. You might have to run the check multiple times to identify cascading dependencies (dependencies for dependencies).
* Improved the way updating and identifying new plugins works and reacts with the user interface.

# Version 1.1.0.16 (2015-02-22)
* Auto grouping of plugins is now significantly faster.
* Updating information on plugins from server now works significantly faster.
* Improved the file view when scanning for new files and folders

# Version 1.1.0.13 (2015-02-09)
* Fixed a bug that occured on launch after upgrading directly to version 1.1.0.12 from 1.1.0.10 or below.
* Fixed a bug that occured when opening the plugin window on a folder that was previously saved in version 1.1.0.10.

# Version 1.1.0.12 (2015-01-31)
* Bugfix for error that would occur if you tried to open a plugin folder with a garbled remote plugin id.

# Version 1.1.0.11 (2015-01-30)

* Plugins can be recognized from a server during installation
* Auto group plugins known by a server works during folder scan
* Plugins can be updated with information from a server

# Version 1.1.0.10 (2015-01-26)

* Plugin and Userfolder is stored inside user folders to make it easier to share user folders across PCs while still making them easy to manage.
* Drag and drop plugin installation has been implemented. Drag a plugin onto either the main window or to a plugin file window (where you can see all the plugins in a user folder). Tada!
* Various performance and stability improvements

# Version 1.1.0.7 (2015-01-11)

* Added user folder overview window - Currently it only holds a button for accessing the plugins of the selected folder. Will be expanded with further options in the future
* Connection to the dependency server has been disabled as the server was badly made and needs to be re-made.
* Various performance and stability improvements

# Version 1.1.0.6 (2014-10-19)

* Fixed autosave settings that would prevent autosaving from being enabled.

# Version 1.1.0.5 (2014-09-28)

* Fixed a bug that would cause the application to crash if you attempted to start the game while you have selected an empty user folder.
* Application settings are now stored as a json document in %APPDATA%\Local\Irradiated Games\SimCity 4 Buddy\Configuration\Settings.json
* Launcher settings are now stored as a json document in %APPDATA%\Local\Irradiated Games\SimCity 4 Buddy\Configuration\LauncherSettings.json
* Added menu option for opening the user folder in a native file explorer
* Various performance and stability improvements

# Version 1.1.0.3 (2014-05-15)

* Application now handles disconnects (more) gracefully

# Version 1.1.0.1 (2014-05-14)

* Fixed a bug that would cause the game to always launch in window mode despite of settings changes.