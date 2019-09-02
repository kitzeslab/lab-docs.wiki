Table of contents:

* [Install packages](#install-packages)
* [User setup](#user-setup)
* [MongoDB](#mongodb)
* [JupyterHub](#jupyterhub)

# Install packages

### Downloads from web
Web downloads:
* [Google Chrome](https://www.google.com/chrome/)
* [Homebrew](https://brew.sh/)
* [iTerm2](https://www.iterm2.com/)
* [Anaconda](https://www.anaconda.com/download/#macos), Python 3.7 version
* [Box](https://www.box.com/resources/downloads/drive) - set up with JAKLAB account
* [Kaleidoscope](https://www.wildlifeacoustics.com/download/kaleidoscope-software) (requires login);
   Activate subscription to Kaleidoscope Pro by going to License > Activate subscription
* [XQuartz](https://www.xquartz.org/)
* [Java Development Kit](http://www.oracle.com/technetwork/java/javase/downloads/index.html)

Move all `.dmg`s and other download files to trash!

Homebrew & conda packages:
```
$ brew install vim git libsamplerate tmux wget
$ conda install pymongo
$ conda install -c conda-forge opencv
$ conda install -c anaconda docopt shapely
```

### Python as a framework

On Mac, using `matplotlib` requires that we use python as a framework. Not doing so results in an error: 
```
**RuntimeError**: Python is not installed as a framework. The Mac OS X backend will not be able to function correctly if Python is not installed as a framework. See the Python documentation for more information on installing Python as a framework on Mac OS X. Please either reinstall Python as a framework, or try one of the other backends.
```


We did several things to try to fix this error, but we aren't sure which was the true ticket. I wasn't here for most of this process, so I can only recount bits and pieces of it.

* We installed `python.app`: `$ conda install -c conda-forge python.app`, but decided we could work around it.
* The `matplotlib` documentation suggested that we use `pythonw` instead of `python`. With Python in `/usr/bin/pythonw`, we started Python files with the following line: `#!/usr/bin/env pythonw`. The instruction at this point was that if we were using `conda`, we were to use `pythonw`, otherwise use regular Python. 
* But we were still getting errors with `matplotlib`. We ended up creating a file, `/Users/kitzeslab/.matplotlib/matplotlibrc`, with the text `backend: TkAgg`. That seemed to fix the problem. Now, all files are prepended with the line `#!/usr/bin/env python` instead of `pythonw`.


# User setup

### Install SSH for users
Make sure Eric has enabled the desired port/hostname. Open System Preferences > Sharing > enable Remote Login.

### Create user accounts

### User accounts

TODO: add `conda` to users' `.bashrc` or `.bash_profile` automatically:

```
$ cat .bash_profile
# added by Anaconda3 2019.07 installer
# >>> conda init >>>
# !! Contents within this block are managed by 'conda init' !!
__conda_setup="$(CONDA_REPORT_ERRORS=false '/anaconda3/bin/conda' shell.bash hook 2> /dev/null)"
if [ $? -eq 0 ]; then
    \eval "$__conda_setup"
else
    if [ -f "/anaconda3/etc/profile.d/conda.sh" ]; then
        . "/anaconda3/etc/profile.d/conda.sh"
        CONDA_CHANGEPS1=false conda activate base
    else
        \export PATH="/anaconda3/bin:$PATH"
    fi
fi
unset __conda_setup
# <<< conda init <<<
```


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


# JupyterHub

Set JupyterHub to run as a service.

### Initial setup
* After installing Anaconda (link above), verify location of Python: `$ which python` (expected output: `/anaconda3/bin/python`)
* Update conda: `$ conda update -n base conda`
* Install dependencies: `$ brew install node` 
* More dependencies (NOT ENTIRELY SURE IF THIS IS NECESSARY): `$ sudo npm install -g configurable-http-proxy`
* Verify `node` is installed with `$ node -v` and NPM is installed with `$ npm -v`
* Install desired packages (note that `r-essentials` includes the R kernel for JupyterHub): 
  ```conda install -c conda-forge jupyterhub r-essentials r-igraph```


At this point, you should be able to use JupyterHub:
```
$ sudo env "PATH=$PATH" jupyterhub
```

### Configuration

Create a config file and move it to the recommended directory, `/etc/jupyterhub/`:

```
$ jupyterhub --generate-config 
$ sudo mkdir /etc/jupyterhub
$ sudo mv jupyterhub_config.py /etc/jupyterhub/
```

Make a directory for the cookie secret:
```
$ sudo mkdir /etc/jupyterhub/jupyterhub_cookie_secret
```

Add the following lines to the config file (all of the defaults are commented out 
in the generated config file; they can be kept around for reference):

```
c.JupyterHub.cookie_secret_file = '/etc/jupyterhub/jupyterhub_cookie_secret'
c.JupyterHub.port = 80
c.Spawner.cmd = ['/anaconda3/bin/jupyter-labhub']
c.Spawner.default_url = '/lab'
c.Authenticator.admin_users = {'admin'}
```

Now we can run using:

```
sudo env="PATH=$PATH" jupyterhub -f /etc/jupyterhub/jupyterhub_config.py
```



(To get out of JupyterLab mode, the user only has to replace `/lab` with `/tree` in the URL while accessing the server.)

### As a service

Save the following in `/Library/LaunchDaemons/local.jupyterhub.plist`:
```
<plist version="1.0">
<dict>
	<key>KeepAlive</key>
	<true/>

	<key>Label</key>
	<string>local.jupyterhub</string>

	<key>ProgramArguments</key>
	<array>
		<string>/anaconda3/bin/jupyterhub</string>
		<string>--config=/etc/jupyterhub/jupyterhub_config.py</string>
	</array>

	<key>OnDemand</key>
	<true/> 

	<key>ServiceDescription</key>
	<string>JupyterHub Service</string>

	<key>WorkingDirectory</key>
	<string>/etc/jupyterhub</string>

	<key>StandardOutPath</key>
	<string>/var/log/jupyterhub.stdout</string>

	<key>StandardErrorPath</key>
	<string>/var/log/jupyterhub.stderr</string>

	<key>EnvironmentVariables</key>
	<dict>
		<key>PATH</key>
		<string>/Library/TeX/Distributions/.DefaultTeX/Contents/Programs/texbin:/anaconda3/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/opt/X11/bin</string>
	</dict>

	<key>RunAtLoad</key>
	<true/>
</dict>
</plist>
```

* Change permissions on that file: `chmod 644 /Library/LaunchDaemons/local.jupyterhub.plist`
* Load into launchd: `launchctl load /Library/LaunchDaemons/local.jupyterhub.plist`
* Start it: `launchctl start local.jupyterhub`

Now JupyterHub should start automatically on login.


### R for JupyterHub

R should already be installed on the machine at this point--it was installed with JupyterHub. (See above)
Manage R using R's command line package manager
```
$ R
> install.packages("spatstat", "nimble")
```

### Make `/Volumes/lacie` accessible on JupyterLab

For some reason, JupyterLab wasn't allowing users to navigate to `/Volumes/lacie`. Instead we made a symlink to it on `/`: `$ sudo ln -s /Volumes/lacie /lacie`
