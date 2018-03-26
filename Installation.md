### This guide assume you have [Python 2.7](https://www.python.org/downloads/) installed already. Python 3.x is not supported.

----

Operating Systems:

* [Windows](#windows)
* [Linux](#linux)
* [FreeBSD](#freebsd)
* [FreeNAS](#freenas)
* [macOS](#macos)
* [Docker](#docker)
* [Synology](#synology)
* [QNAP](#qnap)
* [ReadyNAS](#readynas)
* [Thecus NAS](#thecus-nas)
* [ArchLinux](#archlinux)

----

## Windows

Very well done [video installation guide by Byte My Bits](https://youtu.be/G2m5UJqHYRs) for Method 2.

* Method 1 (easy):
  * Download Tautulli from GitHub: https://github.com/Tautulli/Tautulli/zipball/master
  * Extract the ZIP file.
  * Double click `Tautulli.py`.
  * Tautulli will be loaded in your browser or listening @ http://localhost:8181.
  * Create a shortcut to `Tautulli.py` and copy that to your startup folder (`C:\Documents and Settings\<Username>\Start Menu\Programs\Startup` or `C:\Users\<Username>\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup`) to startup Tautulli when Windows starts.

* Method 2 (preferred):
  > **NOTE**: This will install extra shell extensions and make adjustments to your path environment.
 
  * Go to https://gitforwindows.org/ and download `git`.
  * Run the installer, select all the defaults except for the section called "Adjusting your PATH environment" - here select **"Use Git from the Windows command prompt"**
  * Complete the rest of the installation with the default options.
  * Right click on your desktop and select "Git Gui".
  * Select "Clone Existing Repository".
  * In the "Source Location" enter: `https://github.com/Tautulli/Tautulli.git`
  * In "Target Directory" create a new folder where you want to install Tautulli to.
  * Click "Clone".
  * When it's finished a Git Gui windows will appear, just close this Window.
  * Browse to where you cloned the Tautulli repository and double click `Tautulli.py`.

To run as a daemon on Windows refer to [Install as a daemon](Install-as-a-daemon#windows).

## Linux
Tautulli will be installed to `/opt/Tautulli`.

* Open a terminal
* Install Git
  * Ubuntu/Debian: `sudo apt-get install git-core`
  * Fedora: `sudo yum install git`
* Type: `cd /opt`
* Type: `git clone https://github.com/Tautulli/Tautulli.git`
* Type: `cd Tautulli`
* Type: `python Tautulli.py`
* Tautulli will be loaded in your browser or listening on http://localhost:8181
* To start Tautulli on startup, refer to [Install as a daemon](Install-as-a-daemon#linux-systemd)


## FreeBSD
Tautulli will be installed to `/usr/local/share/Tautulli`.

* Open a terminal
* Install pre-requisites:
`sudo pkg install python2 py27-sqlite3 py27-openssl py27-pycryptodome security/ca_root_nss git`
* Type: `cd /usr/local/share/`
* Type: `sudo git clone https://github.com/Tautulli/Tautulli.git`
* Fix permissions:
    * Allow _all_ users to run: `sudo chmod -R 777 Tautulli`
    _OR_
    * Allow only a certain user to run: `sudo chown -R tautulli:tautulli Tautulli`
    _OR_
    * If using the pkg version of plexmediaserver use: `sudo chown -R plex:plex Tautulli`
* Type: `cd Tautulli`
* Type: `python2 Tautulli.py`
* Tautulli will be loaded in your browser or listening on http://localhost:8181
* To start Tautulli on startup, refer to [Install as a daemon](Install-as-a-daemon#freebsd)


## FreeNAS
Instructions by [Supa on the FreeNAS forums](https://forums.freenas.org/index.php?threads/how-to-install-plexpy-in-a-freenas-9-3-jail.38589/#post-234202).

Tautulli will be installed to `/usr/local/share/Tautulli`.

* Create a new jail for Tautulli (you can also install it within the PMS jail if you wish)
* Open the jail shell.
* Install pre-requisites:
`pkg install python2 py27-sqlite3 py27-openssl py27-pycryptodome security/ca_root_nss git`
* Type: `cd /usr/local/share/`
* Type: `git clone https://github.com/Tautulli/Tautulli.git`
* Fix permissions:
    * Allow all users to run: `chmod -R 777 Tautulli`
    _OR_
    * Allow only a certain user to run: `chown -R user:group Tautulli`
* Type: `cd Tautulli`
* Type: `python2 Tautulli.py`
* Tautulli will be loaded in your browser or listening on http://localhost:8181 (http://[JAIL-IP]:8181)
* To start Tautulli on startup, refer to [Install as a daemon](Install-as-a-daemon#freenas)


## Mac OSX
Tautulli will be installed to `/Applications/Tautulli`

* Method 1 (easy):
  * Download Tautulli from GitHub: https://github.com/Tautulli/Tautulli/zipball/master
  * Extract the zip to `/Applications/Tautulli`. Make sure you extract the files directly in the root.
  * Open a terminal
  * Type: `cd /Applications/Tautulli`
* Method 2 (preferred):
  * Open a terminal
  * Install Git. This can be done via `xcode-select --install`
  * Type: `cd /Applications/`
  * Type: `git clone https://github.com/Tautulli/Tautulli.git`
  * Type: `cd Tautulli`
* Type: `python Tautulli.py`
* Tautulli will be loaded in your browser or listening on http://localhost:8181.
* To start Tautulli on startup, refer to [Install as a daemon](Install-as-a-daemon#mac-os-x)


## Docker

You can install Tautulli on devices that support Docker using the [official Docker container](https://hub.docker.com/r/tautulli/tautulli/).


## Synology

You can install Tautulli on Synology devices using [Docker](#docker). 


## QNAP

You can install Tautulli on QNAP devices using the `.qpkg` by QNAP_Stephane:
* [QNAP Club](https://qnapclub.eu/en/qpkg/557)
* [QNAP forum thread](https://forum.qnap.com/viewtopic.php?f=320&t=139879)


## ReadyNAS

You can install Tautulli on ReadyNAS devices using the [ReadyNAS app by Mhynlo](http://apps.readynas.com/pages/?page_id=9).


## Thecus NAS

You can install Tautulli on Thecus devices using the [Thecus app by outkastm](https://forum.thecus.com/showthread.php?tid=12768&pid=70628#pid70628).


## ArchLinux

You can install Tautulli on ArchLinux using the [AUR package by fryfrog/Sonic-Y3k](https://aur.archlinux.org/packages/tautulli/).