### Operating Systems:

* [Windows and macOS](#windows-and-macos)

----

## Windows and macOS

* Tautulli v2.5 and above can be installed on Windows or macOS _without_ needing to install Python. You can download the new Windows `.exe` or macOS `.pkg` installer from the [GitHub Releases page](https://github.com/Tautulli/Tautulli/releases/latest).

### Instructions for reinstalling Tautulli using the app installer

1. Go to the Tautulli Settings > Help & Info page and click on the "Database File" link to download a copy of your Tautulli database.
    * You may also want to write down/take screenshots of your Tautulli settings pages so that you can reconfigure it after reinstalling.
    * Libraries, Users, Notification Agents, Newsletter Agents, and Mobile Devices are stored in the database so those will be automatically re-imported after reinstalling.
1. Shutdown Tautulli.
1. Install Tautulli using the Windows `.exe` or macOS `.pkg` installer.
1. Start Tautulli and complete the setup wizard.
1. Go to the Tautulli Settings > Import & Backup page and re-import the database file you saved in step 1.
1. Once you have the database imported and Tautulli successfully configured, you may uninstall the previous version of Tautulli by deleting the old folder.

### Notes:

* Python still needs to be installed if you are running Python script notifications.

* Running Tautulli in the background on startup can be enabled by checking Tautulli Settings > Web Interface > Launch at System Startup.
    * **Warning**: Make sure to remove any previous Tautulli shortcut from your startup folder or task in Windows Task Scheduler on Windows, or `.plist` files in your `LaunchAgents` folder on macOS, to prevent conflicts with the Tautulli setting!

* To update Tautulli using the app installer, just download and run the new installer when a new update is available.