### Operating Systems:

* [Windows / macOS](#windows--macos)
* [Linux / FreeBSD / FreeNAS](#linux--freebsd--freenas)

----

## Windows / macOS

### Important changes:

Running Tautulli in the background on startup can be enabled by checking Tautulli Settings > Web Interface > Launch at System Startup.
  * **Warning**: Make sure to remove any previous Tautulli shortcut from your startup folder or task in Windows Task Scheduler on Windows, or `.plist` files in your `LaunchAgents` folder on macOS, to prevent conflicts with the Tautulli setting! Refer to the deprecated instructions in the [[Install as a Daemon]] page.

### Instructions for reinstalling Tautulli using the app installer:

* Tautulli v2.5 and above can be installed on Windows or macOS (10.14 or newer) _without_ needing to install Python. You can download the new Windows `.exe` or macOS `.pkg` installer from the [GitHub Releases page](https://github.com/Tautulli/Tautulli/releases/latest).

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

Depending on how you have Python 2 or 3 installed on your system, Tautulli _may_ fail to start up as a daemon and you might need to edit your system startup script with the path to your `python3` interpreter. You can _either_ remove your existing startup script and redo the [[Install as a Daemon]] instructions or modify your existing startup script with the steps below.

#### Linux:

1. Get the path to your `python3` interpreter using `command -v python3`.
    * Note: You may need to replace `python3` with the correct value for your system (e.g.  `python3.7`).
1. Edit `/lib/systemd/system/tautulli.service`.
1. Add the path to your `python3` interpreter from step 1 to the start of the `ExecStart=` command (e.g. `/usr/bin/python3`).
    * Example:
      ```
      ExecStart=/usr/bin/python3 /opt/Tautulli/Tautulli.py --config /opt/Tautulli/config.ini --datadir /opt/Tautulli --quiet --daemon --nolaunch
      ```
1. Start Tautulli with `sudo systemctl daemon-reload && sudo systemctl start tautulli.service`.

#### FreeBSD / FreeNAS

1. Get the path to your `python3` interpreter using `command -v python3`.
    * Note: You may need to replace `python3` with the correct value for your system (e.g.  `python3.7`).
1. Edit `/usr/local/etc/rc.d/tautulli`.
1. Add the path to your `python3` interpreter from step 1 above the `command` line (line 41) (e.g. `command_interpreter="/usr/local/bin/python3"`).
    * Example:
      ```
      command_interpreter="/usr/local/bin/python3"
      command="${tautulli_dir}/Tautulli.py"
      command_args="--daemon --pidfile ${tautulli_pid} --quiet --nolaunch ${tautulli_flags}"
      ```
1. Start Tautulli with `service tautulli start`
    * **Note:** You may ignore the warning `/usr/local/etc/rc.d/tautulli: WARNING: $command_interpreter /usr/local/bin/python3 != python`.

#### Notes:

* If Tautulli will not start with the error `ImportError: bad magic number in 'pkg_resources'`, run the `clean_pyc.sh` file inside the Tautulli `contrib` folder.
  ```
  cd /path/to/Tautulli/contrib
  ./clean_pyc.sh
  ```