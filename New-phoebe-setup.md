# Initial setup

Start with a single administrator account, `kitzeslab`.

## Install packages

### Web downloads
[Google Chrome](https://www.google.com/chrome/)

[Homebrew](https://brew.sh/)

[iTerm2](https://www.iterm2.com/)

Add shortcut (Ctrl + Option + T) to open iTerm2:
* Open Automator
* File > New > Service > Choose
* At the top of Automator's editor, choose "no input" and "any application"
* Drag the "Launch Application" action from the left menu into the editing area, then select iTerm in that action
* Save it (e.g. "Launch iTerm") and close Automator
* Open System Preferences > Keyboard > Shortcuts 
* Select Services in the right menu and scroll down to "General." Then set the shortcut under your service.

[Anaconda](https://www.anaconda.com/download/#macos), Python 3.6 version

[Box](https://www.box.com/resources/downloads/drive) - set up with JAKLAB account

[Kaleidoscope](https://www.wildlifeacoustics.com/download/kaleidoscope-software) (requires login)
* Activate subscription to Kaleidoscope Pro by going to License > Activate subscription

[XQuartz](https://www.xquartz.org/)

[Java Development Kit](http://www.oracle.com/technetwork/java/javase/downloads/index.html)

Move all `.dmg`s and other download files to trash!

### Misc. packages

Homebrew packages:

```
$ brew install vim git mongodb
$ brew tap homebrew/services
```

Conda packages:
```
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

Install `mongodb`:

```
$ brew install mongodb
```

Start the service:
```
$ brew services start mongodb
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
* Create new conda environment: `conda create -n jupyterhub anaconda`
* Switch to environment: `conda activate jupyterhub`
* Install desired packages (note that `r-essentials` includes the R kernel for JupyterHub): 
  
  ```conda install -c conda-forge jupyterhub r-essentials r-igraph```

At this point, you should be able to use JupyterHub while in the `jupyterhub` environment.
Run it using:
```
$ sudo env "PATH=$PATH" jupyterhub
```

### Configuration


* Create a cookie secret:
```
$ sudo mkdir /srv/jupyterhub
$ openssl rand -hex 32 > "cookie_secret"
$ sudo mv cookie_secret /srv/jupyterhub/
$ chmod 600 /srv/jupyterhub/cookie_secret
```

* Generate a configuration file and move it to the recommended directory:
```
$ jupyterhub --generate-config 
$ sudo mkdir /etc/jupyterhub
$ sudo mv jupyterhub_config.py /etc/jupyterhub/
```

* Uncomment & edit the default lines in the config file to:

```
# Configure administrators
c.Authenticator.admin_users = {'kitzeslab'}

# Automatically start into JupyterLab
c.Spawner.default_url = '/lab'

# Set location of cookie secret
c.JupyterHub.cookie_secret_file = '/srv/jupyterhub/cookie_secret'
```

(To get out of JupyterLab mode, the user only has to replace `/lab` with `/tree` in the URL while accessing the server.)

Now we can run using:

```
sudo env="PATH=$PATH" jupyterhub -f /etc/jupyterhub/jupyterhub_config.py
```

### R for JupyterHub

R should already be installed on the machine at this point (see above). 
* Install the kernel required to run R: `$ conda install -c r r-irkernel`
* But manage R using R's package manager, through the R CLI:
```
$ R
> install.packages("spatstat")
```

# TODO: weird error here--R build failed somehow

## Enable SSH

# TODO: ask Eric

## Anaconda envs?

# Maintaining `sora`

## Mongo

run the daemon

## Updates

### Homebrew
` brew update`

### Anaconda & R

To update: navigate to the `anaconda` directory and run `conda update conda`.

Environments:

Create an environment called `r` with the base anaconda packages:
```
$ conda create -n r anaconda
```

Switch to that environment and install the necessities:


## Homebrew challenges

https://hashrocket.com/blog/posts/keep-anaconda-from-constricting-your-homebrew-installs

## Check logs
We should establish logs for:

* JupyterHub - through output redirection (e.g. `jupyterhub &>> /var/log/jupyterhub.log`)
* Backups