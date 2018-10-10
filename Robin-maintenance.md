Table of contents

* [Filesystem](#filesystem)
* [Services](#services)
* [Packages](#maintain-packages)
* [Backups](#backups)

# Filesystem

### Organization

All audio data, code, projects, etc. are stored on `lacie`, whereas `seagate1` stores backups of the system. *Note: backups of `lacie` are stored elsewhere. For more information, see the Backups section.*

The structure of `lacie` should be maintained as follows:
* `projects1`
    - folders for individual lab members
* `data`: acoustic data
    - `tests`: data generated for tests of equipment, etc.
    - `field-data`: date-labeled folders for our own data
    - other data, e.g., from collaborators, open datasets, etc.
* and any other folders, like non-acoustic data, code, etc.


### Storage

Some helpful maintenance commands:
* List block devices: `diskutil list`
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


### Anaconda

* Only install packages from the `admin` account
* To update: navigate to the `anaconda` directory and run `conda update conda`.
* To update packages (be careful! Using this could break how programs work!): `conda update --all`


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

### Run long programs: `tmux`

This package allows you run programs in the background. This is helpful for long programs that you'd like to keep running, even if you leave.

* New tmux session: `tmux new -s <descriptive-session-name>`
* Detach from session: ^B then D
* View sessions: `tmux ls`
* Reattach to session: `tmux attach -t <descriptive-session-name>`


# Backups

We have two main components of our system to back up: the system itself, and our stored files and data. Our system is backed up using Time Machine, which saves regular captures of the system to `seagate1`. Our external data are backed up using two cloud services: Box, and Backblaze.

Among these, the only part of the process that is not automated is the backup to Box. After all data from a certain field date are added to the computer, zip the date folder and store the zipped folder on the desktop. Then use FileZilla to log into the Kitzes Lab Pitt account and back up the zipped folder to Box. Use server `ftp.box.com` and port `21`.
