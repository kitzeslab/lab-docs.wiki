JupyterHub is a service that allows multiple users to run Jupyter Notebooks from one server. 
This document describes how to install JupyterHub and its dependencies onto a machine running Ubuntu 18.04.

Our setup is behind a university firewall and secondary VPN, so we have no need to set up 
a security system for it, but those instructions can be found in HTML comments at the bottom of this 
document. 

# Install Dependencies
- [x] **Python 3.4 or greater**: We are using Python 3.6 distributed by Anaconda.
- [x] **`nodejs` and `npm`**
- [x] **Domain name**: we have one: `phoebe.<rest of domain name>`
- [ ] **TLS certification**: we don't need HTTPS access, but we might in the future

## Install Anaconda
Because we have no sense of self-preservation, 
we are just going to install Anaconda--and JupyterHub--
on the `kitzeslab` administrator account.
Note that this means any `conda` updates or installs 
have to be done from the `kitzeslab` account.

[Download Anaconda for Linux (Python 3.6 version)](https://www.anaconda.com/download/#linux) 
and run the script to install it:
```
$ bash ~/Downloads/Anaconda3-5.1.0-Linux-x86_64.sh
```
Accept the license terms, then press ENTER to confirm installation in the default location (`~/anaconda3`). 
Once installation is complete, select "yes" to prepend the Anaconda3 install location to the PATH in `~/.bashrc`,
and "no" to avoid downloading Microsoft VSCode.

Restart your terminal and verify your Python path, then update `conda` to make sure it's nice and current:

```
$ which python
/home/kitzeslab/anaconda3/bin/python
$ conda update -n base conda
```

## Install `nodejs/npm`

First, make sure you can install software from all repositories.
Open Software & Updates > Ubuntu Software. 
Ensure that the first 4 check boxes on this tab are enabled.

```
$ sudo apt-get install npm nodejs
```

#### NOTE: HAD TO DEVIATE FROM INSTALLATION PROCEDURE
recommended package was `nodejs-legacy`


# Install & Configure JupyterHub


Following the guide [here](http://jupyterhub.readthedocs.io/en/latest/getting-started/index.html)

Install JupyterHub & Jupyter notebook (to run servers locally):

```
$ conda install -c conda-forge jupyterhub
$ conda install notebook
```
Now you can start jupyterhub just by running the following.
(If initiated without administrator privileges, other users won't be able to access the Hub.)

```
$ sudo env "PATH=$PATH" jupyterhub
```

<!--
It's annoying to type that extra `env "PATH=$PATH"` just to get permission
to use this one program, so instead, let's add the Anaconda path to the
sudoer path. We do this by creating a file in `/etc/sudoers.d/`. 
All files within this directory are read by the default 
`/etc/sudoers` file. Let's call 
our new file `anaconda`, and edit it using `visudo`, the standard editing tool for sudo-path 
modification.

```
$ sudo visudo -f /etc/sudoers.d/anaconda
```
-->

## Generating a default config file
JupyterHub can be configured using a configuration file.
If a config file doesn't already exist, you can make one. It's recommended that configuration files
sit in `/etc/jupyterhub`, so generate a config file then move it to that directory:

```
$ jupyterhub --generate-config 
$ sudo mkdir /etc/jupyterhub
$ sudo mv jupyterhub_config.py /etc/jupyterhub/
```

We will review how to start JupyterHub with this configuration file, but first we need to
make some modifications to the file.

## General configuration

Logging can be set up with a file like so:
```
c.JupyterHub.extra_log_file = '/var/log/jupyterhub.log'
```

Administrators have the ability to take actions on users' behalf, e.g. stopping
and restarting their services. The Admin user list can be configured as follows:
```
c.Authenticator.admin_users = {'tessarhinehart', 'jkitzes'}
```

Lastly, we can set the server to start automatically into JupyterLab using
the following option:

```
c.Spawner.default_url = '/lab'
```

To get out of JupyterLab mode, the user only has to replace `/lab` with `/tree` in the 
URL while accessing the server.

## Cookie secret
The cookie secret is an encryption key that encrypts browser cookies used for authentication.
Generate this key using:

```
$ sudo mkdir /srv/jupyterhub
$ openssl rand -hex 32 > "cookie_secret"
$ sudo mv cookie_secret /srv/jupyterhub/
```

<!--
(For some reason I get a permissions error if I try to direct the output to 
`/srv/jupyterhub/cookie_secret`, even while using `sudo`)
-->

Change its permissions to owner-only rw:

```
$ chmod 600 /srv/jupyterhub/cookie_secret
```

Specify its location by uncommenting and modifying the relevant line in the config file:

```
c.JupyterHub.cookie_secret_file = '/srv/jupyterhub/cookie_secret'
```

## Install R for JupyterHub

I had previously installed RStudio, so first I uninstall it and the R that came with it:

```
$ sudo apt-get remove rstudio
$ sudo apt autoremove
```

Now `$ which R` gives no response (after reloading the PATH), so we're ready to proceed.
Keep in mind that due to installing `conda` in the `kitzeslab` home directory, we need
to be on the `kitzeslab` account to run these commands.

```
$ conda install -c r r
$ conda install -c r r-irkernel 
```

Manage installation using R's package manager, through the R command line interpreter:
```
$ R
> install.packages("spatstat")
```


# Additional information

* Jupyter Notebook itself can be configured. For instance, we could change the
  starting directory of the notebook server.
  ```
  c.Spawner.notebook_dir = '~/notebooks/'
  ```

* An **authenticator** to allow users to login to the Hub. By default,
  JupyterHub on Linux uses PAM, which allows all system users on `phoebe` to login.
  
* External services can help maintain the Hub. For instance, one could use the `cull_idle_servers`
  script to monitor and kill idle single-user servers every so often. 
  See the documentation for how to do that.

* The Proxy authentication token is a secret token that the Hub uses to authenticate 
  its requests to the Proxy. In this setup, I am not setting the Proxy authentication token.
  By default the Hub will generate a random key itself. 

  As a result, whenever the Hub is restarted, the Proxy must also be restarted.
  This is the default behavior in a system where the Proxy is a subprocess of the Hub,
  as it is in this setup.





# JupyterHub as a service


## Setting up JupyterHub as a service
This procedure is modified from the procedure
in [this document under heading "Ubuntu/Debian Anaconda3 with systemd"](https://github.com/jupyterhub/jupyterhub/wiki/Run-jupyterhub-as-a-system-service).

Save the following as `/etc/systemd/system/jupyter.service`. (If you want the service to be named
something different, save it as `jupyterhub.service`, etc.)

```
[Unit]
Description=Jupyter Notebook
After=syslog.target network.target

[Service]
Type=simple
User=root
ExecStart=/home/kitzeslab/anaconda3/bin/jupyterhub -f /etc/jupyterhub/jupyterhub_config.py
Environment="PATH=/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/home/kitzeslab/anaconda3/bin:$PATH"

[Install]
WantedBy=multi-user.target
```

When you create or change a `.service` file, you must reload the `systemctl` daemon:

```
$ sudo systemctl daemon-reload # update b/c of new/changed .service file
```

Finally, ensure the service automatically starts when the machine reboots:

```
$ sudo systemctl enable jupyter
```

## Service maintenance

Some useful commands for checking on the status of the service:

```
$ systemctl status jupyter
$ systemctl is-enabled jupyter
```

Stop the hub for maintenance:

```
$ sudo systemctl stop jupyter
```

If you don't have JupyterHub enabled on reboot, or if you have
stopped it to perform maintenance, restart it with:

```
$ sudo systemctl start jupyter 
$ systemctl status jupyter
```

If you do the above and the service fails to start, check to see 
if there is still a `configurable-http-proxy` instance running, 
and kill it if there is:

```
$ ps aux | grep configurable-http-proxy
```

Prevent the service from running at startup:

```
$ sudo systemctl disable jupyter
```

Users can log in at `http://localhost:8000` (note that there is no https) :( 






<!-- ########################################################################## -->
<!-- ######################### HERE THERE BE MONSTERS ######################### -->
<!-- ########################################################################## -->


<!-- ######################### SECURITY ######################### -->
<!-- 
## Security 
These instructions form a starting point, and aren't guaranteed to work.

## TODO: **Obtaining TLS certificate and key for HTTPS communication**

Use the [Certbot ACME client](https://certbot.eff.org/) to enable HTTPS using a certificate 
from [Let's Encrypt](https://letsencrypt.org/), a Linux Foundation project.

On Ubuntu 16.04, we run the following commands to add Certbot's package archive to our list of
repositories, and `apt-get` to install Certbot.

```
$ apt-get update
$ apt-get install software-properties-common
$ add-apt-repository ppa:certbot/certbot
$ apt-get update
$ apt-get install certbot 
```

After installing Certbot, run the following command and follow the instructions:
```
$ sudo certbot certonly
```
I chose option (1) Spin up a temporary webserver (standalone), 
as our computer doesn't have a webserver (webroot?).
At this stage, I used my Pitt email address for urgent renewal and security notices. 
After agreeing to the terms of service, I keyed in `phoebe`'s domain name.

At this stage I realized that the TLS certification process doesn't work because 
`phoebe` is behind a firewall. Since we don't strictly need this level 
of security, I'm just going to hope that JupyterHub works without it.


#### TODO: TLS certification
Had you generated a TLS key & certificate above, you would
specify the paths to the key and the certificate in the config file (after editing to include phoebe's domain name):

```
c.JupyterHub.ssl_key = '/etc/letsencrypt/live/phoebe.<rest of domain name>/privkey.pem'
c.JupyterHub.ssl_cert = '/etc/letsencrypt/live/phoebe.<rest of domain name>/fullchain.pem'
```
## Setting up IP address
By default, the JupyterHub Proxy listens to port 8000. 
We may change it to listen to port 443, as that's the default for SSL/HTTPS.
In that case, we'll put this line in the config file:
```
c.JupyterHub.port = 443
```
Again by default, Jupyter is available on all network interfaces. 
Thus, you can access Phoebe at `http://phoebe.<rest of domain name>:8000` 
or any other public IP or domain. 
-->



<!-- ######################### IF NOT SET UP AS SERVICE ######################### -->
<!--
### Easy alias

To make it a little easier to start the hub, set up an alias for the command:

```
$ sudo env "PATH=$PATH" jupyterhub -f /etc/jupyterhub/jupyterhub_config.py 
```

by adding the following lines at the bottom of `~/.bashrc`:

```
# alias for admin-privileged JupyterHub startup
alias sudohub='sudo env "PATH=$PATH" jupyterhub -f /etc/jupyterhub/jupyterhub_config.py'
```


# Managing JupyterHub

Our lab's practice is to just leave JupyterHub running. 
If the system ever has to go down for maintenance, 
we'll start JupyterHub using this command (see the alias set above): 

```
$ sudohub
```

Administrators can access the admin panel from within the hub.

To stop the hub, a simple `Ctrl+c` will do.

-->
