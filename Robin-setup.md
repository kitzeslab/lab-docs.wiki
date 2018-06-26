# Initial setup

Start with a single administrator account, `kitzeslab`.

## Install packages

### Web downloads
* [Google Chrome](https://www.google.com/chrome/)
* [Homebrew](https://brew.sh/)
* [iTerm2](https://www.iterm2.com/)
* [Anaconda](https://www.anaconda.com/download/#macos), Python 3.6 version
* [Box](https://www.box.com/resources/downloads/drive) - set up with JAKLAB account
* [Kaleidoscope](https://www.wildlifeacoustics.com/download/kaleidoscope-software) (requires login)
  
   Activate subscription to Kaleidoscope Pro by going to License > Activate subscription

* [XQuartz](https://www.xquartz.org/)
* [Java Development Kit](http://www.oracle.com/technetwork/java/javase/downloads/index.html)

Move all `.dmg`s and other download files to trash!

### Misc. packages

Homebrew & conda packages:

```
$ brew install vim git
$ conda install pymongo
$ conda install -c conda-forge opencv
```

#TODO: on installing r-essentials, got:
```
   If this is your first install of dbus, automatically load on login with:
        mkdir -p ~/Library/LaunchAgents
        cp /anaconda3/envs/jupyter_test/org.freedesktop.dbus-session.plist ~/Library/LaunchAgents/
        launchctl load -w ~/Library/LaunchAgents/org.freedesktop.dbus-session.plist

    If this is an upgrade and you already have the org.freedesktop.dbus-session.plist loaded:
        launchctl unload -w ~/Library/LaunchAgents/org.freedesktop.dbus-session.plist
        cp /anaconda3/envs/jupyter_test/org.freedesktop.dbus-session.plist ~/Library/LaunchAgents/
        launchctl load -w ~/Library/LaunchAgents/org.freedesktop.dbus-session.plist
```

## Set up `mongodb`

* Install `mongodb`: `$ brew install mongodb`
* Set up Homebrew service manager:

```
$ brew tap homebrew/services
$ sudo brew services start mongodb
$ brew services list
```

# TODO
might need to create `/data/db`, etc., set service to start on startup, etc.

## Set up JupyterHub

### Initial setup
* After installing Anaconda (link above), verify location of Python:
```
$ which python 
/anaconda3/bin/python
```

* Update conda: `$ conda update -n base conda`
* Install dependencies: `$ brew install node`
* Verify `node` is installed with `$ node -v` and NPM is installed with `$ npm -v`
* Install desired packages (note that `r-essentials` includes the R kernel for JupyterHub): 
  
  ```conda install -c conda-forge jupyterhub r-essentials r-igraph```

At this point, you should be able to use JupyterHub while in the `jupyterhub` environment.
Run it using:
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


sudo jupyterhub 
cookie secret file
admin users
lab
start into /Users/kitzeslab/Documents
environment variables


(To get out of JupyterLab mode, the user only has to replace `/lab` with `/tree` in the URL while accessing the server.)
-->

# TODO: Desires in comments above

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



### R for JupyterHub

R should already be installed on the machine at this point (see above).
Manage R using R's command line package manager
```
$ R
> install.packages("spatstat")
```

# TODO: as service

## Enable SSH

# TODO: ask Eric

# Maintaining `robin`

## Mongo

run the daemon

## Updates

### Homebrew
` brew update`

### Maintaining Anaconda, R, and JupyterHub

To update: navigate to the `anaconda` directory and run `conda update conda`.

Only install packages from the kitzeslab account for now

## Homebrew challenges

https://hashrocket.com/blog/posts/keep-anaconda-from-constricting-your-homebrew-installs

## Check logs
We should establish logs for:

* JupyterHub - through output redirection (e.g. `jupyterhub &>> /var/log/jupyterhub.log`)
* Backups