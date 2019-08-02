Table of contents

* [Filesystem](#filesystem)
* [Services](#services)
* [Packages](#maintain-packages)
* [Backups](#backups)

# Filesystem

### Organization

The structure of our external hard drives should be maintained as follows:
* `lacie`
    - `projects1`: folders for individual lab members
    - other non-acoustic data folders
    - outside code
* `seagate1`: time machine backup of computer except for external HDs
* `seagate2`: windows NTFS-formatted hard drive
* `seagate3`: acoustic data
    - `tests`: data generated for tests of equipment, etc.
    - `field-data`: date-labeled folders for our own data
    - other data, e.g., from collaborators, open datasets, etc.


*Note: backups of external hard drives are stored elsewhere. For more information, see the Backups section.*

### Storage

Some helpful maintenance commands:
* List devices to be mounted: `diskutil list`
* Mount a device, e.g. `/dev/disk1s1`: `diskutil mount /dev/disk1s1`
* Show where filesystems are mounted: `mount`
* View percentage storage capacity used on mounts: `df -h`


# Services

Both MongoDB and JupyterHub are system services under `/Library/LaunchDaemons/`.
To maintain these services, use `launchctl`.

If you need to edit the services' configurations, you can do so by editing the respective
`.plist` file under `/Library/LaunchDaemons/` and reloading the service using the following code. 
Before doing this, **ensure that no processes will be interrupted**, e.g. choose "Running" from the 
side menu in JupyterLab and double-check that any notebooks with running kernels are saved and
aren't actively running code.

```
sudo launchctl unload /Library/LaunchDaemons/<.plist name>
sudo launchctl load /Library/LaunchDaemons/<.plist name>
sudo launchctl start /Library/LaunchDaemons/<.plist name>
sudo launchctl list | grep local #sudo is required due to root having a separate list than user
```

If `launchctl start` doesn't start the service, restart the computer.


# Maintain packages

### pip

`pip` needs to be pointed toward the Anaconda pip at `/anaconda3/bin/pip`. 

### Anaconda

* Only install packages from the `admin` account
* To update: navigate to the `anaconda` directory and run `conda update conda`.
* To update packages (be careful! Using this could break how programs work!): `conda update --all`

Occasionally export our conda environments to the `environments/` directory in this repository.
Name environment as `conda-<environment_name>_<date_of_export>`. For instance:

```
$ cd ~/lab-docs
$ conda env export --name root > environment/conda-root_20190730.txt
```

### R for JupyterHub

R should already be installed on the machine at this point--it was installed with JupyterHub. (See above)
Manage R using R's command line package manager
```
$ R
> install.packages("spatstat", "nimble")
```

### Homebrew

TODO: other maintenance commands

* To update Homebrew itself and download package updates: ` brew update`
* To install package upgrades: `brew upgrade`


# Services

### Check logs

As specified by our plist files above, we have logs for MongoDB and JupyterHub in the following locations:
* MongoDB: `/usr/local/var/log/mongodb/output.log`
* JupyterHub:
   * Error: `/var/log/jupyterhub.stdout`
   * Output: `/var/log/jupyterhub.stderr`

### TODO: establish logs for backups
Will update this when it comes up

# Backups

We have two main components of our system to back up: the system itself, and our stored files and data. Our system is backed up using Time Machine, which saves regular captures of the system to `seagate1`. Our external data are backed up using Backblaze cloud service.

When we used Box, it was not an automated process. To replicate this process: After all data from a certain field date are added to the computer, zip the date folder and store the zipped folder on the desktop. Then use FileZilla to log into the Kitzes Lab Pitt account and back up the zipped folder to Box. Use server `ftp.box.com` and port `21`.

# Misc.

Occasionally too many logins will be active and Mac will not allow more logins. (The maximum is 10 logins.) This happens, for instance, when SSH sessions are disconnected without logging out--so one user can be "logged in" multiple times.

To kill these inactive logins via the terminal:
* Use `tty` to see what session you're currently using. (You don't want to kill your own session.)
* Investigate what users are idle using the `w` command.
    - If the TTY is "console" then the user physically accessed the computer.
    - If the TTY is is `s001` or similar, then the user accessed the session through bash. These are the sessions to kill; remove any that have been inactive for a long time.

     $ w
     13:19  up 54 days, 18:55, 10 users, load averages: 2.05 2.10 2.13
     USER     TTY      FROM              LOGIN@  IDLE WHAT
     admin    s002     -                10Jan19 54days -

* Find the inactive sessions' PIDs by looking up their TTY: 

      $ ps -ft s002
      UID   PID  PPID   C STIME   TTY           TIME CMD
      0  6014  6013   0 11Jan19 ttys002    0:00.02 login -pflq admin /bin/bash


* Kill the session(s) using `sudo kill <PID> <PID> ...`. Use `-9` flag to force if you have to. For instance,

      $ sudo kill -9 6014 