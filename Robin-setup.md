# TODO: openbird info
[reorganize this section]
conda install -c conda-forge python.app

Might have to install python as a framework

Now python in /usr/bin/pythonw

If using conda, use pythonw, otherwise use python

-- packages --

For openbird: we have used `pip install --user` - can just delete these if there are problems - should install in ~/.local

-- tmux --

for things that have to run a long time & you want to keep running if you have to leave

* New tmux session: `tmux new -s <descriptive-session-name>`
* Detach from session: ^B then D
* View sessions: `tmux ls`
* Reattach to session: `tmux attach -t <descriptive-session-name>`


# Initial setup

Start with a single administrator account, `kitzeslab`.

## Install packages

### Web downloads
* [Google Chrome](https://www.google.com/chrome/)
* [Homebrew](https://brew.sh/)
* [iTerm2](https://www.iterm2.com/)
* [Anaconda](https://www.anaconda.com/download/#macos), Python 3.6 version
* [Box](https://www.box.com/resources/downloads/drive) - set up with JAKLAB account
* [Kaleidoscope](https://www.wildlifeacoustics.com/download/kaleidoscope-software) (requires login);
   Activate subscription to Kaleidoscope Pro by going to License > Activate subscription
* [XQuartz](https://www.xquartz.org/)
* [Java Development Kit](http://www.oracle.com/technetwork/java/javase/downloads/index.html)

Move all `.dmg`s and other download files to trash!

### Misc. packages

Homebrew & conda packages:

```
$ brew install vim git libsamplerate tmux
$ conda install pymongo
$ conda install -c conda-forge opencv
```

## Set up `mongodb`

* Install `mongodb`: `$ brew install mongodb`
* Set up Homebrew service manager:

```
$ brew tap homebrew/services
$ brew services start mongodb
$ brew services list
```

Thanks to `brew services start mongodb`, mongodb is started and will restart on startup.

Data are stored in `/data/db`.

#TODO: how to move /data/db if necessary?

## Set up JupyterHub

### Initial setup
* After installing Anaconda (link above), verify location of Python: `$ which python` (expected output: `/anaconda3/bin/python`)
* Update conda: `$ conda update -n base conda`
* Install dependencies: `$ brew install node`
* Verify `node` is installed with `$ node -v` and NPM is installed with `$ npm -v`
* Install desired packages (note that `r-essentials` includes the R kernel for JupyterHub): 
  ```conda install -c conda-forge jupyterhub r-essentials r-igraph```

At this point, you should be able to use JupyterHub:
```
$ sudo env "PATH=$PATH" jupyterhub
```

### Configuration

<!--
* Create a cookie secret:
```
$ sudo mkdir /srv/jupyterhub
$ openssl rand -hex 32 > "cookie_secret"
$ sudo mv cookie_secret /srv/jupyterhub/
$ chmod 600 /srv/jupyterhub/cookie_secret
```

Set its location in the config file:
```
# Set location of cookie secret
c.JupyterHub.cookie_secret_file = '/srv/jupyterhub/cookie_secret'
```

* Generate a configuration file and move it to the recommended directory:
```
$ jupyterhub --generate-config 
$ sudo mkdir /etc/jupyterhub
$ sudo mv jupyterhub_config.py /etc/jupyterhub/
```

* Uncomment & edit the default lines in the config file to:

```
# Automatically start into JupyterLab
c.Spawner.default_url = '/lab'

# Configure administrators
c.Authenticator.admin_users = {'admin'}
```

Now we can run using:

```
sudo env="PATH=$PATH" jupyterhub -f /etc/jupyterhub/jupyterhub_config.py
```



(To get out of JupyterLab mode, the user only has to replace `/lab` with `/tree` in the URL while accessing the server.)

Save the following in `/Library/LaunchDaemons/local.jupyterhub.plist`:
```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>Label</key>
	<string>local.jupyterhub</string>
	<key>ProgramArguments</key>
	<array>	
		<string>/anaconda3/bin/jupyterhub</string>
		<string>--Spawner.default_url='/lab'</string>
	</array>
	<key>EnvironmentVariables</key>
	<dict>
		<key>PATH</key>
		<string>/anaconda3/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/opt/X11/bin</string>
	</dict>
	<key>StandardOutPath</key>
	<string>/Users/admin/Logs/jupyterhub.stout</string>
	<key>StandardErrorPath</key>
	<string>/Users/admin/Logs/jupyterhub.stderr</string>
	<key>RunAtLoad</key>
	<true/>
</dict>
</plist>
```

Change permissions: `chmod 644 /Library/LaunchDaemons/local.jupyterhub.plist`

Load into launchd: `sudo launchctl load -w /Library/LaunchDaemons/local.jupyterhub.plist`

DESIRES:

sudo jupyterhub 
cookie secret file
admin users
lab
start into /Users/kitzeslab/Documents
environment variables

--> 


# TODO: Desires in commented-out notes above

### R for JupyterHub

R should already be installed on the machine at this point--it was installed with JupyterHub. (See above)
Manage R using R's command line package manager
```
$ R
> install.packages("spatstat", "nimble")
```



## Enable SSH for users

Make sure Eric has enabled the desired port/hostname. To allow users to SSH, you'll have to add them to the SSH group, `com.apple.access_ssh`.

Edit some system settings as well: open System Preferences > Sharing > enable Remote Login. Prevent the computer from sleeping when its screen is off at System Preferences > Energy Saver.

# Maintaining `robin`

## TODO: Backups 

## Storage

* List block devices: `diskutil list`
* Show where filesystems are mounted: `mount`
* View percentage storage capacity used on mounts: `df -h`

## Services

`mongo` is using `brew services`, e.g. `brew services restart mongodb`. 

## Updates

### TODO: update this - Homebrew
` brew update`

### TODO: update this - Anaconda, R, and JupyterHub

* To update: navigate to the `anaconda` directory and run `conda update conda`.
* To update packages (be careful! Using this could break how programs work!): `conda update --all`
* Only install packages from the `admin` account

## TODO: Homebrew challenges

https://hashrocket.com/blog/posts/keep-anaconda-from-constricting-your-homebrew-installs

## TODO: Check logs
We should establish logs for:

* JupyterHub - through output redirection (e.g. `jupyterhub &>> /var/log/jupyterhub.log`)
* Backups
