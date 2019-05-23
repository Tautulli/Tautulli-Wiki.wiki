### These steps are presented as guidelines. Your results may vary, depending on operating system, installation path and other settings.

----

### Operating Systems:

* [Windows](#windows)
* [Linux (systemd)](#linux-systemd)
* [FreeBSD](#freebsd)
* [FreeNAS](#freenas)
* [macOS](#macos)
* [Ubuntu (<15.10)](#ubuntu-1510)

----

## Windows

### Interactive
This will start Tautulli in the background when you login to Windows without the command prompt.

* Make sure Tautulli is shutdown. `Tautulli > Settings > Shutdown`
* Create a new shortcut ([screenshot](https://github.com/Tautulli/Tautulli-Wiki/wiki/images/new_shortcut.png)) in your startup folder with
  * Target: `C:\Python27\pythonw.exe C:\Tautulli\Tautulli.py`
  * Start in: `C:\Python27`
* Start Tautulli with the shortcut

### Non Interactive
This will start Tautulli in the background when your computer starts, regardless of whether you are logged in.

* Make sure Tautulli is shutdown. `Tautulli > Settings > Shutdown`
* Create a new text file and [enter the following line](https://github.com/Tautulli/Tautulli-Wiki/wiki/images/new_command_file.png): 

      Start C:\Python27\pythonw.exe C:\Tautulli\Tautulli.py

* Save the file in your Tautulli folder as `Tautulli.cmd` (e.g. `C:\Tautulli\Tautulli.cmd`)
* Open the "Run" dialog window (<kbd>Win</kbd>+<kbd>R</kbd>) and run `%windir%\system32\taskschd.msc` to open your Windows Task Scheduler.
* Create a new task with the following settings:
  * [General](https://github.com/Tautulli/Tautulli-Wiki/wiki/images/create_task_general.png):
    * Name: Tautulli
    * (•) Run whether user is logged on or not
    * Configure for: Windows 10 (select your own Windows version)
  * [Triggers](https://github.com/Tautulli/Tautulli-Wiki/wiki/images/create_task_triggers.png):
    * Add a new trigger:
      * Begin the task: At startup
      * [✓] Delay task for: 30 seconds (to allow your server to start up, adjust as necessary)
      * Click OK
  * [Actions](https://github.com/Tautulli/Tautulli-Wiki/wiki/images/create_task_actions.png):
    * Add a new action:
      * Action: Start a program
      * Program/script: `C:\Tautulli\Tautulli.cmd`
      * Click OK
  * [Settings](https://github.com/Tautulli/Tautulli-Wiki/wiki/images/create_task_settings.png):
    * [✓] Allow task to be run on demand
    * [✓] Run task as soon as possible after a scheduled start is missed
    * [✓] If the task fails, restart every: 1 minute
    * Attempt to restart up to: 3 times
    * [✓] If the running task does not end when requested, force it to stop
    * If the task is already running, then the following rule applies: Do not start a new instance
  * Click OK
* Tautulli should show up in the [list of Active Tasks](https://github.com/Tautulli/Tautulli-Wiki/wiki/images/list_of_active_tasks.png).
* Double click on the task, then [click "Run" on the right hand side](https://github.com/Tautulli/Tautulli-Wiki/wiki/images/click_run_on_right.png). The status will change the "Running".
* Once Tautulli has started, the [status should change back to "Ready" and the last run result should say "The operation completed successfully (0x0)"](https://github.com/Tautulli/Tautulli-Wiki/wiki/images/status_is_ready.png).
* In your Windows Task Manager, there should be a ["pythonw.exe" background process running](https://github.com/Tautulli/Tautulli-Wiki/wiki/images/pythonw_background_process.png).

## macOS

Tested on Mac OS X 10.11.3. Assumes Tautulli is installed to `/Applications/Tautulli`

If you need to specify a version of Python, edit `com.Tautulli.tautulli.plist`

* Make sure Tautulli is shutdown. `Tautulli > Settings > Shutdown`
* Create the `~/Library/LaunchAgents` using the following command:

      mkdir -p ~/Library/LaunchAgents

* Copy the `.plist` file with the following command:

      cp /Applications/Tautulli/init-scripts/init.osx ~/Library/LaunchAgents/com.Tautulli.tautulli.plist

* To start Tautulli run the following command:

      launchctl load ~/Library/LaunchAgents/com.Tautulli.tautulli.plist

* To stop Tautulli run the following command:

      launchctl unload ~/Library/LaunchAgents/com.Tautulli.tautulli.plist


## Linux (systemd)

Use the following service script for CentOS, Fedora, Debian, Ubuntu, etc. that uses systemd. The instructions are in the script file.
* https://github.com/Tautulli/Tautulli/blob/master/init-scripts/init.systemd


## FreeBSD

This assumes Tautulli is installed to `/usr/local/share/Tautulli` as per installation instructions, and user is `tautulli`. You can make your own user using: `sudo adduser`

* Make sure Tautulli is shutdown. `Tautulli > Settings > Shutdown`
* Ensure user permissions are correct:

      sudo chown -R tautulli:tautulli /usr/local/share/Tautulli

* Copy init script:

      sudo cp /usr/local/share/Tautulli/init-scripts/init.freebsd /usr/local/etc/rc.d/tautulli

* Enable at boot:

      sudo sysrc tautulli_enable="YES"

* To start:

      sudo service tautulli start

  * You can use `service tautulli [start | stop | restart | status]` to start/stop/restart or check the status of the Tautulli service

Optional:
* If you need to change user:

      sudo sysrc tautulli_user="USERNAME"

  * Set user permissions for the Tautulli directory:

        chown -R USERNAME:GROUPNAME /usr/local/share/Tautulli

* Run from another directory:

      sudo sysrc tautulli_dir="DIRECTORY"


## FreeNAS

Instructions by [Supa on the FreeNAS forums](https://forums.freenas.org/index.php?threads/how-to-install-plexpy-in-a-freenas-9-3-jail.38589/#post-234202).

This assumes Tautulli is installed to `/usr/local/share/Tautulli` as per installation instructions, and user is `root`.

To automate the Tautulli script just do this in the jail shell (in root directory):
* Make sure Tautulli is shutdown. `Tautulli > Settings > Shutdown`
* Ensure user permissions are correct:

      chown -R root:wheel /usr/local/share/Tautulli

* Copy init script:

      cp /usr/local/share/Tautulli/init-scripts/init.freenas /usr/local/etc/rc.d/tautulli

* Set user to run:

      sysrc tautulli_user="root"

* Enable at boot:

      sysrc tautulli_enable="YES"

* To start:

      service tautulli start

  * You can use `service tautulli [start | stop | restart | status]` to start/stop/restart or check the status of the Tautulli service

Optional:
* If you need to change user:

      sysrc tautulli_user="USERNAME"

  * Set user permissions for the Tautulli directory:

        chown -R USERNAME:GROUPNAME /usr/local/share/Tautulli

* Run from another directory:

      sysrc tautulli_dir="DIRECTORY"


## Ubuntu (<15.10)

This installation assumes Tautulli is installed to `/opt/Tautulli`. Make sure all paths are correct and accessible. A common mistake is that a daemon user has no read and/or write permissions.

For other versions of Ubuntu:
* Make sure Tautulli is shutdown. `Tautulli > Settings > Shutdown`

      cd /opt/Tautulli
      sudo touch /etc/default/tautulli

* Optional:

      sudo adduser --system --no-create-home tautulli
      sudo chown tautulli:nogroup -R /opt/Tautulli

* Adjust settings in `/etc/default/tautulli`. See the comments in [`/opt/Tautulli/init-scripts/init.ubuntu`](https://github.com/Tautulli/Tautulli/blob/master/init-scripts/init.ubuntu) for the list of parameters.

      sudo chmod +x /opt/Tautulli/init-scripts/init.ubuntu
      sudo cp /opt/Tautulli/init-scripts/init.ubuntu /etc/init.d/tautulli
      sudo update-rc.d tautulli defaults
      sudo service tautulli [start | stop | reload | restart]
