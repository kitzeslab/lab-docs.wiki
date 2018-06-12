If you ever have to trash `phoebe`'s OS, you can use this document to reconfigure it. This also describes how to maintain the operating system during regular usage.

Just remember, trashing the OS will also trash any data--so make sure to safely unmount and unplug the external 
hard drive to eliminate the risk of mistakes, and ensure there is a second copy of all
`/home/` directory data and backups on the cloud.

# Initial setup

## The basics
Install Ubuntu 18.04 with a single administrator account, `kitzeslab`. **Do not add user accounts yet!**
       
## Install packages

### SSH install & config

Install packages necessary for SSHing:

       $ sudo apt-get install openssh-server openssh-client
       
Search for other packages using `apt search <package name>` 

Then each user can follow 
[these instructions](https://gist.github.com/rhine3/5bd93ed0d3bb2cab6290e46e6dcb0627)
to set up easy SSH

### Python packages
Set up Anaconda/JupyterHub using 
[these instructions](https://gist.github.com/rhine3/369ba7588091f8c5b3eb2214465bbe4d).

Install necessary Python & R packages using `conda`:

       $ conda install pymongo
       $ conda install -c r r-igraph 
       $ conda install -c conda-forge opencv
      

### Misc. packages

Linux packages:

       $ sudo apt-get install vim git
       $ sudo apt-get install mongodb
       $ sudo apt-get install filezilla
       
### Kaleidoscope

Save the `wxWidgets` package from the 
[Wildlife Acoustics downloads page](https://www.wildlifeacoustics.com/download/kaleidoscope-software).
Untar the package and move it to `/usr/local/lib`:

	$ tar xvjf <path to wxWidgets tar.bz2>
	$ sudo mv <path to wxWidgets dir> /usr/local/lib
	
	
Now use GTK to build wxWidgets:

	$ sudo apt-get install gtk2.0
	$ cd /usr/local/lib/wxWidgets-3.0.2
	$ sudo mkdir build-gtk
	$ cd build-gtk
	$ sudo ../configure --with-gtk

More dependencies...

	$ sudo apt-get install libcurl4
	$ sudo apt-get install libwxgtk3.0-0v5  #not even sure this is the right one to install...


Then download the Kaleidoscope `.rpm` from the same webpage, and install `alien` to transform it to a `.deb`:

       $ sudo apt-get install alien
       $ sudo alien <path to kaleidoscope .rpm>
       
Use `dpkg` to install Kaleidoscope and check its location:

       $ sudo dpkg -i <path to kaleidoscope .deb>
       $ which kaleidoscope
       /usr/local/bin/kaleidoscope

Finally, Kaleidoscope requires that `LD_LIBRARY_PATH` be set and include `/usr/local/lib`.
Because I really don't want to set this path globally, I made a wrapper script instead
in `/usr/local/bin/scripts/kaleidoscope-wrapper.sh`:


```
#!/bin/sh
LD_LIBRARY_PATH=/usr/local/lib
export LD_LIBRARY_PATH
exec /usr/local/bin/kaleidoscope $@
```

Make the wrapper executable:

```
$ sudo chmod +x /usr/local/bin/scripts/kaleidoscope-wrapper.sh 
$ ls -l /usr/local/bin/scripts/
total 4
-rwxr-xr-x 1 root root 100 Jun  1 14:22 kaleidoscope-wrapper.sh
```
       

## Set up external hard drive

Our external hard drive should mount automatically on startup.

Make a copy of the fstab file just in case something goes horribly wrong:

      $ sudo cp /etc/fstab /etc/fstab.old

Make a mount point for the directory:

      $ sudo mkdir /media/seagate

Plug external hard drive into computer (duh) and get its UUID:

      $ sudo blkid
      /dev/loop0: TYPE="squashfs"
      ...
      /dev/sdf2: LABEL="Seagate Expansion Drive" UUID="3CB2CD7FB2CD3E60" TYPE="ntfs" PARTLABEL="Basic data partition" PARTUUID="9b23cd5e-7a18-4f09-8f55-d45d2c224ac0

Add the following line to `/etc/fstab`, separated by **tabs**

      UUID=3CB2CD7FB2CD3E60   /media/seagate ntfs  async,auto,rw   0  2


## Enable firewall

One time only: enable firewall on startup 
(only necessary to run if you ever randomly decide to disable the firewall--DON'T)

```
$ sudo ufw enable
```

### Figure out ip range
While on VPN, run `ifconfig`: IP address on the VPN is utun1 (or whatever, maybe utun0, just depends)

### Allow computers on VPN to punch through firewall to various ports

/24 means any ipaddr from 0 to 255

```
$ sudo ufw allow from 10.195.77.0/24 to any port 22 # for ssh from computers on the VPN
$ sudo ufw allow from 10.195.77.0/24 to any port 27017 # exposing mongo from computers on the VPN
$ sudo ufw allow from 10.195.77.0/24 to any port 8000 # exposing jupyterhub from computers on the VPN
```

## Make a default profile
Make a backup of the current `/etc/profile`:
```
cp /etc/profile ~/etc_profile.bak
```

Modify `/etc/profile` to add the `conda` path:
```
paths=(
# conda, python, etc. for all users
/home/kitzeslab/anaconda3/bin
)
for path in ${paths[@]}; do
	PATH=$path:$PATH
done
export PATH
```

## At this point, you can make new user accounts.


## Set up backups & error reporting

To set up backups, follow the backup protocol.

To set up error reporting, create a file, `/root/.forward` with the following contents:

```
root@localhost, kitzeslab@gmail.com
```



# Maintenance

## Updates & `shutdown`

To update packages (i.e. whenever you log in and see 
"X packages can be updated; X updates are security updates."

```
$ sudo apt-get update && sudo apt-get dist-upgrade
```

Shutting down the computer safely is important. If you need
to reboot, make sure to inform all users in advance: advise
them to save their files, and not to work on the computer at that 
time. You may want to run an extra backup right before you shut down.

Bring the system down "gently" can be accomplished using `shutdown`.

For instance, for a safe reboot: `shutdown -r`; for a safe power-off `shutdown -P`.

Here are a list of flags for `shutdown`:
```
-r  Requests that the system be rebooted after it has been brought down
-h  Requests that the system be either halted or powered off after it has been brought down, with the choice as to which left up to the system
-H  Requests that the system be halted after it has been brought down
-P  Requests that the system be powered off after it has been brought down
-c  Cancels a running shutdown. TIME is not specified with this option, the first argument is MESSAGE
-k  Only send out the warning messages and disable logins, do not actually bring the system down
```

## Monitoring computer status

### Check system mail
With the setup above, system mail can be checked at `/var/mail/root`
as well as on our lab gmail account.

### Services
Check whether our services (`mongodb`, `jupyter`, `ufw`) are running (UFW: "uncomplicated firewall")
```
$ systemctl status <service>
```

## Installing new packages 

### Complicated installs
If the package seems like it may be complicated or messy, do a test install 
by booting from a Ubuntu flashdrive. Just press F12 to get to `phoebe`'s boot loader,
then boot from the flashdrive. 

You'll want to select options like "try Ubuntu without installing", etc. Obviously, 
this method means you may not have some dependencies or helpful programs, and some system settings will be 
different. For instance, you may have to install `vim`, add the `universe` repository in Software & Updates, etc. 

### Manage R

Manage installation using R's package manager, through the R command line interpreter.

Check for the package in `conda` before you attempt to install through the CLI

** For now, only run this command as `kitzeslab`: need to test whether `sudo R` or even just regular `R` installs packages in the right place under any account **

```
$ R
> install.packages("spatstat", "nimble")
> update.packages()
```


## Sudo commands

Some commands, e.g. `pip`, aren't in our `sudo` path. 
If you have trouble running a command using `sudo`, 
For these types of commands, run:

```
$ sudo $(which pip) <rest of command>
```

## Virtual terminals
login manager runs from 1 (ctrl+alt+f1)

visual interface runs from 2 (ctrl+alt+f2)


## Data directory

Data that are currently in use are stored in `/home/kitzeslab/Data/`. 

Ideally, there should be a safe, untouchable copy of all data in `/media/seagate/data/`,
but the filesystem on that disk is `nfts`, so it doesn't accept permissions changes.

If we ever get around to it, here's what we should do with those data:

Whenever adding to `/media/seagate/data`, ensure the permissions and ownership are set correctly,
i.e. the ownership should be the `kitzeslab` user and group, and the permissions should be 
read and execute ONLY for all users.

```
$ sudo chmod -R 555 /media/seagate/data/
$ sudo chown -R kitzeslab /media/seagate/data/
$ sudo chgrp -R kitzeslab /media/seagate/data/
```

When permissions are accurately set, the folder's long `ls` list should
look something like this (note the first three columns):

```
$ ls -l /media/seagate/data/
total 20
dr-xr-xr-x 5 kitzeslab kitzeslab 4096 Mar 14  2016 CLO-43SD
dr-xr-xr-x 4 kitzeslab kitzeslab 4096 Mar 15  2016 CLO-43SD-AUDIO
dr-xr-xr-x 7 kitzeslab kitzeslab 4096 May 15 22:21 moth-testing
dr-xr-xr-x 2 kitzeslab kitzeslab 4096 May 15 18:32 MSD-0026-test
dr-xr-xr-x 5 kitzeslab kitzeslab 4096 May 16 10:05 nips4b
```

