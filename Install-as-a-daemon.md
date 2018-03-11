These steps are presented as guidelines. Your results may vary, depending on operating system, installation path and other settings.

## Windows

### Interactive
This will start Tautulli in the background when you login to Windows without the command prompt.

* Make sure Tautulli is shutdown. `Tautulli > Settings > Shutdown`
* Create a new shortcut ([screenshot](https://user-images.githubusercontent.com/9099342/37244452-0aaa8ed4-243e-11e8-9826-9fb97788a893.png)) in your startup folder with
  * Target: `C:\Python27\pythonw.exe C:\Tautulli\Tautulli.py`
  * Start in: `C:\Python27`
* Start Tautulli with the shortcut

### Non Interactive
This will start Tautulli in the background when your computer starts, regardless of whether you are logged in.

* Make sure Tautulli is shutdown. `Tautulli > Settings > Shutdown`
* Create a new text file and [enter the following line](https://user-images.githubusercontent.com/9099342/37248113-c52206f4-247d-11e8-9685-71bec0d95f54.png): `Start C:\Python27\pythonw.exe C:\Tautulli\Tautulli.py`
* Save the file in your Tautulli folder as `Tautulli.cmd` (e.g. `C:\Tautulli\Tautulli.cmd`)
* Open the "Run" dialog window (<kbd>Win</kbd>+<kbd>R</kbd>) and run `%windir%\system32\taskschd.msc` to open your Windows Task Scheduler.
* Create a new task with the following settings:
  * [General](https://user-images.githubusercontent.com/9099342/37244478-7db6c0f0-243e-11e8-810a-12e439e441d5.png):
    * Name: Tautulli
    * (•) Run whether user is logged on or not
    * Configure for: Windows 10 (select your own Windows version)
  * [Triggers](https://user-images.githubusercontent.com/9099342/37244491-ad03531e-243e-11e8-8e40-d94cf675ce05.png):
    * Add a new trigger:
      * Begin the task: At startup
      * [✓] Delay task for: 30 seconds (to allow your server to start up, adjust as necessary)
      * Click OK
  * [Actions](https://user-images.githubusercontent.com/9099342/37244498-ce7a3f8a-243e-11e8-88b3-176801feaee3.png):
    * Add a new action:
      * Action: Start a program
      * Program/script: `C:\Tautulli\Tautulli.cmd`
      * Click OK
  * [Settings](https://user-images.githubusercontent.com/9099342/37244509-f010a8b4-243e-11e8-8473-13bdbfc734b0.png):
    * [✓] Allow task to be run on demand
    * [✓] Run task as soon as possible after a scheduled start is missed
    * [✓] If the task fails, restart every: 1 minute
    * Attempt to restart up to: 3 times
    * [✓] If the running task does not end when requested, force it to stop
    * If the task is already running, then the following rule applies: Do not start a new instance
  * Click OK
* Tautulli should show up in the [list of Active Tasks](https://user-images.githubusercontent.com/9099342/37244522-1dac7096-243f-11e8-9723-57f76d7eaba6.png).
* Double click on the task, then [click "Run" on the right hand side](https://i.imgur.com/Ms3JHif.png). The status will change the "Running".
* Once Tautulli has started, the [status should change back to "Ready" and the last run result should say "The operation completed successfully (0x0)"](https://user-images.githubusercontent.com/9099342/37244538-7061ee60-243f-11e8-8349-50c6c872a952.png).
* In your Windows Task Manager, there should be a ["pythonw.exe" background process running](https://i.imgur.com/y92k9zb.png).


## Linux (systemd)
Use the following service script for CentOS, Fedora, openSUSE, Ubuntu, etc. that uses systemd. The instructions are in the script file.
* https://github.com/Tautulli/Tautulli/blob/master/init-scripts/init.systemd


## Ubuntu (<15.10)
This installation assumes Tautulli is installed to `/opt/Tautulli`. Make sure all paths are correct and accessible. A common mistake is that a daemon user has no read and/or write permissions.

For other versions of Ubuntu:
* Make sure Tautulli is shutdown. `Tautulli > Settings > Shutdown`
* `cd /opt/Tautulli`
* `sudo touch /etc/default/Tautulli`
* Optional:
  * `sudo adduser --system --no-create-home tautulli`
  * `sudo chown tautulli:nogroup -R /opt/Tautulli`
* Adjust settings in `/etc/default/Tautulli`. See the comments in [`/opt/Tautulli/init-scripts/init.ubuntu`](https://github.com/Tautulli/Tautulli/blob/master/init-scripts/init.ubuntu) for the list of parameters.
* `sudo chmod +x /opt/Tautulli/init-scripts/init.ubuntu`
* `sudo ln -s /opt/Tautulli/init-scripts/init.ubuntu /etc/init.d/tautulli`
* `sudo update-rc.d tautulli defaults`
* `sudo service tautulli [start | stop | reload | restart]`


## Mac OS X
Tested on Mac OS X 10.11.3. Assumes Tautulli is installed to `/Applications/Tautulli`

If you need to specify a version of Python, edit `com.Tautulli.tautulli.plist`

* Make sure Tautulli is shutdown. `Tautulli > Settings > Shutdown`
* `cp /Applications/Tautulli/init-scripts/init.osx ~/Library/LaunchAgents/com.Tautulli.tautulli.plist`
* To start Tautulli run `launchctl load ~/Library/LaunchAgents/com.Tautulli.tautulli.plist`
* To stop Tautulli run `launchctl unload ~/Library/LaunchAgents/com.Tautulli.tautulli.plist`


## FreeBSD
This assumes Tautulli is installed to `/usr/local/share/Tautulli` as per installation instructions, and user is `tautulli`. You can make your own user using: `sudo adduser`

* Make sure Tautulli is shutdown. `Tautulli > Settings > Shutdown`
* Ensure user permissions are correct: `sudo chown -R tautulli:tautulli /usr/local/share/Tautulli`
* Copy init script: `sudo cp /usr/local/share/Tautulli/init-scripts/init.freebsd /usr/local/etc/rc.d/tautulli`
* Enable at boot: `sudo sysrc tautulli_enable="YES"`
* To start `sudo service tautulli start`

Optional:
* If you need to change user: `sudo sysrc tautulli_user="USERNAME"`
  * Set user permissions for the Tautulli directory: `chown -R USERNAME:GROUPNAME /usr/local/share/Tautulli`
* Run from another directory: `sudo sysrc tautulli_dir="DIRECTORY"`


## FreeNAS
Instructions by [Supa on the FreeNAS forums](https://forums.freenas.org/index.php?threads/how-to-install-plexpy-in-a-freenas-9-3-jail.38589/#post-234202).

This assumes Tautulli is installed to `/usr/local/share/Tautulli` as per installation instructions, and user is `root`.

To automate the Tautulli script just do this in the jail shell (in root directory):
* Make sure Tautulli is shutdown. `Tautulli > Settings > Shutdown`
* Ensure user permissions are correct: `chown -R root:wheel /usr/local/share/Tautulli`
* Copy init script: `cp /usr/local/share/Tautulli/init-scripts/init.freenas /usr/local/etc/rc.d/tautulli`
* Set user to run: `sysrc tautulli_user="root"`
* Enable at boot: `sysrc tautulli_enable="YES"`
* To start `service tautulli start`
  * You can use `service tautulli [start | stop | restart | status]` to start/stop/restart or check the status of the Tautulli service

Optional:
* If you need to change user: `sysrc tautulli_user="USERNAME"`
  * Set user permissions for the Tautulli directory: `chown -R USERNAME:GROUPNAME /usr/local/share/Tautulli`
* Run from another directory: `sysrc tautulli_dir="DIRECTORY"`