### This guide assume you have [Python 2.7](https://www.python.org/downloads/release/python-2717/) installed already. Python 3.x is not supported.

----

### Operating Systems:

* [Windows](#windows)
* [Linux](#linux)
* [FreeBSD](#freebsd)
* [FreeNAS](#freenas)
* [macOS](#macos)
* [Docker](#docker)
* [Synology](#synology)
* [Western Digital](#western-digital) (Third party)
* [QNAP](#qnap) (Third party)
* [ReadyNAS](#readynas) (Third party)
* [Thecus NAS](#thecus-nas) (Third party)
* [ArchLinux](#archlinux) (Third party)

----

## Windows

[Video installation guide by Byte My Bits](https://youtu.be/G2m5UJqHYRs) for Method 2.

* Install the latest version of [Python 2.7.17](https://www.python.org/downloads/release/python-2717/). Download the `Windows x86-64 MSI installer` and complete the installation with all the default options.

* Method 1 (easy):
  * Download Tautulli from GitHub: https://github.com/Tautulli/Tautulli/zipball/master
  * Extract the ZIP file.
  * Double click `Tautulli.py`.
  * Tautulli will be loaded in your browser or listening on http://localhost:8181.
  * To run Tautulli in the background on startup without the console window, refer to [Install as a daemon](Install-as-a-daemon#windows).

* Method 2 (preferred):
  > **NOTE**: This will install extra shell extensions and make adjustments to your path environment.

  * Go to https://gitforwindows.org/ and download `git`.
  * Run the installer, select all the defaults except for the section called "Adjusting your PATH environment" - here select **"Git from the command line and also from 3rd-party software"**.
  * Complete the rest of the installation with the default options.
  * Right click on your desktop and select "Git Gui".
  * Select "Clone Existing Repository".
  * In the "Source Location" enter: `https://github.com/Tautulli/Tautulli.git`
  * In the "Target Directory" enter a new folder where you want to install Tautulli to (e.g. `C:\Tautulli`).
  * Click "Clone".
  * When it's finished a Git Gui windows will appear, just close this Window.
  * Browse to where you cloned the Tautulli repository (e.g. `C:\Tautulli`) in Windows Explorer.
  * Double click `Tautulli.py` to start Tautulli.
  * Tautulli will be loaded in your browser or listening on http://localhost:8181.
  * To run Tautulli in the background on startup without the console window, refer to [Install as a daemon](Install-as-a-daemon#windows).


## macOS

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
* Type: `python Tautulli.py` to start Tautulli
* Tautulli will be loaded in your browser or listening on http://localhost:8181.
* To run Tautulli in the background on startup, refer to [Install as a daemon](Install-as-a-daemon#macos)


## Linux

Tautulli will be installed to `/opt/Tautulli`.

* Open a terminal
* Install Git
  * Ubuntu/Debian: `sudo apt-get install git-core`
  * Fedora: `sudo yum install git`
* Install prerequisites:
  * Ubuntu/Debian: `sudo apt-get install python python-setuptools tzdata`
  * Fedora: `sudo yum install python python2-setuptools`
* Type: `cd /opt`
* Type: `sudo git clone https://github.com/Tautulli/Tautulli.git`
* Optional:
  * Ubuntu/Debian: `sudo addgroup tautulli && sudo adduser --system --no-create-home tautulli --ingroup tautulli`
  * CentOS/Fedora: `sudo adduser --system --no-create-home tautulli`
  * `sudo chown tautulli:tautulli -R /opt/Tautulli`
* Type: `cd Tautulli`
* Type: `python Tautulli.py` to start Tautulli
* Tautulli will be loaded in your browser or listening on http://localhost:8181
* To run Tautulli in the background on startup, refer to [Install as a daemon](Install-as-a-daemon#linux-systemd)


## FreeBSD

Tautulli will be installed to `/usr/local/share/Tautulli`.

* Open a terminal
* Install prerequisites:
`sudo pkg install python2 py27-setuptools py27-sqlite3 py27-openssl py27-pycryptodome security/ca_root_nss git-lite`
* Type: `cd /usr/local/share/`
* Type: `sudo git clone https://github.com/Tautulli/Tautulli.git`
* Fix permissions:
    * Allow _all_ users to run: `sudo chmod -R 777 Tautulli`
    _OR_
    * Allow only a certain user to run: `sudo chown -R tautulli:tautulli Tautulli`
    _OR_
    * If using the pkg version of plexmediaserver use: `sudo chown -R plex:plex Tautulli`
* Type: `cd Tautulli`
* Type: `python2 Tautulli.py` to start Tautulli
* Tautulli will be loaded in your browser or listening on http://localhost:8181
* To run Tautulli in the background on startup, refer to [Install as a daemon](Install-as-a-daemon#freebsd)


## FreeNAS

Instructions by [Supa on the FreeNAS forums](https://forums.freenas.org/index.php?threads/how-to-install-plexpy-in-a-freenas-9-3-jail.38589/#post-234202).

Tautulli will be installed to `/usr/local/share/Tautulli`.

* Create a new jail for Tautulli (you can also install it within the PMS jail if you wish)
* Open the jail shell.
* Install prerequisites:
`pkg install python2 py27-setuptools py27-sqlite3 py27-openssl py27-pycryptodome security/ca_root_nss git-lite`
* Type: `cd /usr/local/share/`
* Type: `git clone https://github.com/Tautulli/Tautulli.git`
* Fix permissions:
    * Allow all users to run: `chmod -R 777 Tautulli`
    _OR_
    * Allow only a certain user to run: `chown -R user:group Tautulli`
* Type: `cd Tautulli`
* Type: `python2 Tautulli.py` to start Tautulli
* You should be able to access Tautulli from your computer by going to `http://[JAIL-IP]:8181`. You can find the jail's IP address using `ifconfig`.
* To run Tautulli in the background on startup, refer to [Install as a daemon](Install-as-a-daemon#freenas)


## Docker

### Usage

```
docker create \
  --name=tautulli \
  -v <path to data>:/config \
  -v <path to plexlogs>:/plex_logs:ro \
  -e PGID=<gid> -e PUID=<uid>  \
  -e TZ=<timezone> \
  -p 8181:8181 \
  tautulli/tautulli
```
For shell access while the container is running run `docker exec -it tautulli bash`.

### Parameters

Parameters are split into two halves separated by a colon. The left side represents the host and the right side the container.

**Example**: `-p external:internal` - This shows the port mapping from internal to external of the container.
So `-p 8181:8181` would expose port `8181` from inside the container to be accessible from the host's IP on port `8181`.
`http://<host_ip>:8181` would show you what's running INSIDE the container on port `8181`.

| Parameter | Function |
| :---: | --- |
| `-p 8181` | Port for webui |
| `-v /config` | Contains tautulli config and database |
| `-v /plex_logs` | Map this to [Plex log directory](https://support.plex.tv/articles/200250417-plex-media-server-log-files/) |
| `-e PGID` | GroupID (see below) |
| `-e PUID` | UserID (see below) |
| `-e TZ` | For setting timezone (ex. America/Toronto) |

### User / Group Identifiers:

When using data volumes (`-v` flags) permissions issues can arise between the host OS and the container. To avoid this issue you can specify the user `PUID` and group `PGID`. Ensure the data volume directory on the host is owned by the same user you specify.

In this instance `PUID=1001` and `PGID=1001`. To find yours use `id user` as below:

```
  $ id <dockeruser>
    uid=1001(dockeruser) gid=1001(dockergroup) groups=1001(dockergroup)
```


## Synology

You can easily install *Tautulli* on Synology devices using [Docker](https://github.com/Tautulli/Tautulli-Wiki/wiki/Installation#docker). Depending on your Synology device you may or may not have Docker pre-installed. If your device is 'unsupported' (i.e. Docker is not pre-installed or downloadable through the Synology *Package Center*), follow the guide [here](https://tylermade.net/2017/09/28/how-to-install-docker-on-an-unsupported-synology-nas/) to install it.

Once you have Docker on your Synology, add the [official image](https://hub.docker.com/r/tautulli/tautulli/) for Tautulli. This is done by opening the Docker program and searching the **Registry** tab for Tautulli. At the time of this write-up, the interface looked like [this](https://imgur.com/EqxJT91). The official image is named `tautulli/tautulli` and it may not be the first option listed. Double-click the image entry to download it. Once downloaded you will see the image show up under your **Image** tab. Before installing the image you will need some additional user information.

Depending on your preference, you can create unique users on your system to manage/access your media or you can use the default admin user created during your first start-up. Just make sure that whatever user you use that they have read/write access to your media folders. For this user, you will need their UID and GID. The steps to obtain these are as follows:

1. SSH into your system using [PuTTy](https://www.putty.org/) (if on Windows) or through Terminal (if on Linux or Mac). Be sure to use the appropriate username when logging in.
	- If you're having trouble with this, make sure that [SSH is enabled](http://richardsumilang.com/server/synology/diskstation/enable-ssh-access-to-synology-diskstation/) in your *Terminal and SNMP* settings in your Synology *Control Panel*
2. Type `id`
3. This will return a line with the `uid` of that user and their primary group `gid`.
    ```
    [user@nas ~]$ id
    uid=1001(user) gid=1001(user) groups=1001(user)
    ```

Next, you will want to make sure that you have the prerequisite folders for Tautulli to save config files to. Here's an example general/simplified setup:

```
/root
 ├──/docker
 │   └──/tautulli
 │       └──/config
 └──/Plex
     └── …
```
_Optional_: If you want to be able to view the Plex logs inside Tautulli you will need to add the folder containing those logs to the Tautulli container. You will likely not see the `Plex` folder under your shares. This is because (for some reason) the folder is hidden by default. To unhide the folder:

1. Go to **Control Panel - Shared Folders**
2. Edit the `Plex` share.
3. Add your username as **R/W** permission
4. Save the changes

Obviously, the important folder here is `/root/docker/tautulli/config`. You should ensure that the permissions on this folder allows the user you set later has _full_ rights to the folder. You can fix the permissions by right-clicking on your folders and going to `Properties` and then the `Permission` tab. Assign the appropriate user/group Full Control and if necessary Enable the option *Apply to this folder, sub-folders and files*.

You may need to restart your DiskStation for the change to take effect.

Next, back in the Docker window, double click your `tautulli/tautulli:latest` image to open the *Create Container* window. On the first menu, name your container whatever you want as long as it is identifiable to you and enable [*Execute container using high privilege*](https://github.com/Tautulli/Tautulli-Wiki/wiki/images/high_privilege_container.png). Next, click *Advanced Settings* to open a new window. Next, follow the instructions for the following tabs:

- **Advanced Settings**:
    - Enable *Enable auto-restart*
    - If you wish, create a shortcut on the desktop
- **Volume**:
    - Click *Add Folder* and add the following paths and corresponding Mount Paths. Only enable read-only on the Plex logs mount.

| File/Folder | Mount Path | ☐ Read-Only|
| :------- | :---- | :---: |
| Plex/Library/Application Support/Plex Media Server/Logs | /logs | ☑ |
| docker/tautulli/config | /config | ☐ |

- **Port Settings**:
    - Change the *Local Port* to `8181` to match the *Container Port*. For some reason the default vale of `Auto` almost never works.

| Local Port | Container Port | Type |
| :------- | :---- | :--- |
| 8181| 8181| TCP |

- **Environment**:
    - Add the following *variables* and their respective *value*

| variable | value |
| :------- | :---- |
| PUID | `uid` from your ssh session, eg. `1001` |
| PGID | `gid` from your ssh session, eg. `1001` |
| TZ | [Lookup **TZ** value here](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones), eg. `America/Los_Angeles` |

Finalize the container by applying the *advanced settings* and then following the remaining prompts.

If your container doesn't immediately run, launch it from the Docker window and give it a few dozen seconds to start completely. Your *Tautulli* installation should now be accessible via port 8181 on your DiskStation's local IP address. You can find this under Control Panel -> Network -> Network Interface under `LAN1` or `LAN2`. For example if it shows `192.168.0.5`, then Tautulli can be found at http://192.168.0.5:8181/.


---

### The packages below are created and maintained by a third party. For support, please contact the creator.

## Western Digital

You can install Tautulli on ReadyNAS devices using the [WD package by Tfl](https://community.wd.com/t/package-tautulli-plexpy-adds-monitoring-analytics-and-notifications-for-your-plex-server/217773).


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
