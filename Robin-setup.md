Table of contents:

* [Downloads](#downloades)
* [Anaconda & JupyterHub](#anaconda)
* [User Setup](#user-setup)
* [MongoDB](#mongodb)

# Downloads 
* [Google Chrome](https://www.google.com/chrome/), [iTerm2](https://www.iterm2.com/), [XQuartz](https://www.xquartz.org/), [Java Development Kit](http://www.oracle.com/technetwork/java/javase/downloads/index.html), [Raven Pro](http://ravensoundsoftware.com/raven-pricing); [Kaleidoscope](https://www.wildlifeacoustics.com/download/kaleidoscope-software)
* [Homebrew](https://brew.sh/)
    * Use this to install: `brew install vim git libsamplerate tmux wget`
* [Anaconda](https://www.anaconda.com/download/#macos), Python 3.7 version
    * Use the command line installer to install in root; see setup instructions below

Move all `.dmg`s and other download files to trash!

# Anaconda

* Download Anaconda by `wget`ing the command line installer.
* Run the downloaded installer with `sudo bash` and specify the install location as `/anaconda3`.
* Change ownership of the file to `admin`: `sudo chown -R admin /anaconda3`

#TODO: automatically add conda/python to new users' `.bashrc`; ensure `.bashrc` is sourced in `.bash_profile`
```
# added by Anaconda3 5.2.0 installer
export PATH="/anaconda3/bin:$PATH"
. /anaconda3/etc/profile.d/conda.sh
```

### Personal package management

No conda packages should be installed on the `base` environment. Create conda environments for your projects by doing the following:

        (base) $ conda create --name myenvironmentname
        (base) $ conda activate myenvironmentname
        (myenvironmentname) $ conda install packagesineed
        (myenvironmentname) $ jupyter kernelspec install --user --name myenvironmentname # To use env on JupyterHub
        (myenvironmentname) $ conda deactivate #when you're done

To remove unwanted kernels, remove from both `conda` and `jupyter`:

        (base) $ conda remove --name myenvironmentname
        (base) $ jupyter kernelspec remove myenvironmentname

You may have to log in and out of JuypterHub for `jupyter kernelspec` changes to take place.


### JupyterHub setup

* Install JuypterHub and R in base conda (the only package that should be installed in base conda!)

        (base) $ conda install jupyterhub
        (base) $ conda install -c r r-irkernel

* Create config file for Jupyter, `/etc/jupyterhub/jupyterhub_config.py`:

        $ jupyterhub --generate-config 
        $ sudo mkdir /etc/jupyterhub
        $ sudo mv jupyterhub_config.py /etc/jupyterhub/
        $ sudo vim /etc/jupyterhub/jupyterhub_config.py

  Add the following lines to the config file (all of the defaults are commented out in the generated config file; they can be kept around for reference):

        c.JupyterHub.cookie_secret_file = '/etc/jupyterhub/jupyterhub_cookie_secret'
        c.JupyterHub.port = 80
        c.Spawner.cmd = ['/anaconda3/bin/jupyter-labhub']
        c.Spawner.default_url = '/lab'
        c.Authenticator.admin_users = {'admin'}

* Make directory for cookie-secret: `$ sudo mkdir /etc/jupyterhub/jupyterhub_cookie_secret`
* At this point you can run Jupyterhub with `$ sudo jupyterhub -f /etc/jupyterhub/jupyterhub_config.py`


### Set up as service

* Create `/Library/LaunchDaemons/local.jupyterhub.plist` using [this file](https://github.com/kitzeslab/lab-docs/blob/master/config-files/jupyterhub-plist.md)
* Change permissions on that file: `chmod 644 /Library/LaunchDaemons/local.jupyterhub.plist`
* Load into launchd: `sudo launchctl load /Library/LaunchDaemons/local.jupyterhub.plist`
* Start it: `sudo launchctl start local.jupyterhub`
* This should start JupyterHub, and it should restart on every reboot.

### R for JupyterHub

R should already be installed on the machine at this point--it was installed with JupyterHub. (See above)
Manage R using R's command line package manager
```
$ R
> install.packages("spatstat", "nimble")
```

### Make `/Volumes/lacie` accessible on JupyterLab

For some reason, JupyterLab wasn't allowing users to navigate to `/Volumes/lacie`. Instead we made a symlink to it on `/`: `$ sudo ln -s /Volumes/lacie /lacie`




# User setup

### Install SSH for users
Make sure Eric has enabled the desired port/hostname. Open System Preferences > Sharing > enable Remote Login.

### Create user accounts
Add conda/python to new users' `.bashrc` (see below); ensure `.bashrc` is sourced in `.bash_profile`
```
# added by Anaconda3 5.2.0 installer
export PATH="/anaconda3/bin:$PATH"
. /anaconda3/etc/profile.d/conda.sh
```

### Create JupyterHub server
Have user log into VPN and then enter their username and password into JupyterHub server. The server will take a long time to initialize, but after waiting and refreshing, should work. Refer to other instructions about managing one's packages.




# MongoDB

Set up MongoDB as a service.

<!--

Set up Homebrew service manager - don't do this. Brew services manager assumes you want single-user services.

```
$ brew tap homebrew/services
$ brew services start mongodb
$ brew services list

Thanks to `brew services start mongodb`, mongodb is started and will restart on startup.
```
-->

* See commented-out notes above about not using `brew services`...
* Install `mongodb`: `$ brew install mongodb`
* Save the following in `/Library/LaunchDaemons/local.mongodb.plist`:

```
   <?xml version="1.0" encoding="UTF-8"?>
   <!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
   <plist version="1.0">
   <dict>
     <key>Label</key>
     <string>homebrew.mxcl.mongodb</string>
     <key>ProgramArguments</key>
     <array>
       <string>/usr/local/opt/mongodb/bin/mongod</string>
       <string>--config</string>
       <string>/usr/local/etc/mongod.conf</string>
     </array>
     <key>RunAtLoad</key>
     <true/>
     <key>KeepAlive</key>
     <false/>
     <key>WorkingDirectory</key>
     <string>/usr/local</string>
     <key>StandardErrorPath</key>
     <string>/usr/local/var/log/mongodb/output.log</string>
     <key>StandardOutPath</key>
     <string>/usr/local/var/log/mongodb/output.log</string>
     <key>HardResourceLimits</key>
     <dict>
       <key>NumberOfFiles</key>
       <integer>4096</integer>
     </dict>
     <key>SoftResourceLimits</key>
     <dict>
       <key>NumberOfFiles</key>
       <integer>4096</integer>
     </dict>
   </dict>
   </plist>
```

* Change permissions on that file: `chmod 644 /Library/LaunchDaemons/local.mongodb.plist`
* Load into launchd: `launchctl load /Library/LaunchDaemons/local.mongodb.plist`
* Start it: `launchctl start local.mongodb`

Now MongoDB should start automatically on login. Its data are stored in `/data/db`.
