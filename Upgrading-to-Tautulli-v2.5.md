### Operating Systems:

* [Windows / macOS](#windows--macos)
* [Linux / FreeBSD / FreeNAS](#linux--freebsd--freenas)

----

## Windows / macOS

### Important changes:

Running Tautulli in the background on startup can be enabled by checking Tautulli Settings > Web Interface > Launch at System Startup.
  * **Warning**: Make sure to remove any previous Tautulli shortcut from your startup folder or task in Windows Task Scheduler on Windows, or `.plist` files in your `LaunchAgents` folder on macOS, to prevent conflicts with the Tautulli setting!

### Instructions for reinstalling Tautulli using the app installer:

* Tautulli v2.5 and above can be installed on Windows or macOS _without_ needing to install Python. You can download the new Windows `.exe` or macOS `.pkg` installer from the [GitHub Releases page](https://github.com/Tautulli/Tautulli/releases/latest).

1. Go to the Tautulli Settings > Help & Info page and click on the "Database File" link to download a copy of your Tautulli database.
    * You may also want to write down/take screenshots of your Tautulli settings pages so that you can reconfigure it after reinstalling.
    * Libraries, Users, Notification Agents, Newsletter Agents, and Mobile Devices are stored in the database so those will be automatically re-imported after reinstalling.
1. Shutdown Tautulli.
1. Install Tautulli using the Windows `.exe` or macOS `.pkg` installer.
1. Start Tautulli and complete the setup wizard.
1. Go to the Tautulli Settings > Import & Backup page and re-import the database file you saved in step 1.
1. Once you have the database imported and Tautulli successfully configured, you may uninstall the previous version of Tautulli by deleting the old folder.

#### Notes:

* Python still needs to be installed if you are running Python script notifications.
* To update Tautulli using the app installer, just download and run the new installer when a new update is available.


## Linux / FreeBSD / FreeNAS

### Important changes:

Depending on how you have Python 2 or 3 installed on your system, Tautulli _may_ fail to start up as a daemon and you might need to create a symlink to your `python` environment path.
  * To create a symlink: `ln -s python3.7 /usr/local/bin/python` (replace `python3.7` with your version of Python)
  * Check your `python` variable: `python -V`

If Tautulli will not start with the error `ImportError: bad magic number in 'pkg_resources': b'\x03\xf3\r\n'`, run the `clean_pyc.sh` file inside the Tautulli `contrib` folder.

    cd /path/to/Tautulli/contrib
    ./clean_pyc.sh