If you ever have to trash `phoebe`'s OS, you can use this document to reconfigure it.

Just remember, trashing the OS will also trash any data--so make sure to unplug the external 
hard drive to eliminate the risk of mistakes, and ensure there is a second copy of all
`/home/` directory data and backups on the cloud.

# Initial setup

## The basics
Install Ubuntu 18.04 with a single administrator account, `kitzeslab`. **Do not add user accounts yet!**
       
## Set up SSHing

Install packages necessary for SSHing:

       $ sudo apt-get install openssh-server openssh-client
       

Then each user should follow 
[these instructions](https://gist.github.com/rhine3/5bd93ed0d3bb2cab6290e46e6dcb0627)
to set up their easy SSHing

## Python packages
Set up Anaconda/JupyterHub using 
[these instructions](https://gist.github.com/rhine3/369ba7588091f8c5b3eb2214465bbe4d).

Install necessary Python packages using `conda`:

       $ conda install pymongo
      

## Misc. packages

Linux packages:

       $ sudo apt-get install vim git
       $ sudo apt-get install mongodb
       $ sudo apt-get install filezilla

## Setting up external hard drive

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

## Backups

Follow the backup protocol!


## Finally -- add user accounts

# Maintenance

To update packages (i.e. whenever you log in and see 
"X packages can be updated; X updates are security updates."

```
$ sudo apt-get update && sudo apt-get dist-upgrade
```


## Monitor services

Check whether our services (`mongodb`, `jupyter`, `ufw`) are running (UFW: "uncomplicated firewall")
```
$ systemctl status <service>
```

## Use virtual terminals
login manager runs from 1 (ctrl+alt+f1)

visual interface runs from 2 (ctrl+alt+f2)

## Sudo commands

Some commands, e.g. `pip`, aren't in our `sudo` path. For these types of commands, run:

```
$ sudo $(which pip) <rest of command>
```

## Data directory

Our data are stored in `/home/kitzeslab/Data/`. 

Whenever adding to that directory, ensure the permissions and ownership are set correctly,
i.e. the ownership should be the `kitzeslab` user and group, and the permissions should be 
read and execute ONLY for all users.

```
$ sudo chmod -R 555 /home/kitzeslab/Data
$ sudo chown -R kitzeslab /home/kitzeslab/Data
$ sudo chgrp -R kitzeslab /home/kitzeslab/Data
```

When permissions are accurately set, the folder's long `ls` list should
look something like this (note the first three columns):

```
tessa@phoebe:~$ ls -l /home/kitzeslab/Data/
total 20
dr-xr-xr-x 5 kitzeslab kitzeslab 4096 Mar 14  2016 CLO-43SD
dr-xr-xr-x 4 kitzeslab kitzeslab 4096 Mar 15  2016 CLO-43SD-AUDIO
dr-xr-xr-x 7 kitzeslab kitzeslab 4096 May 15 22:21 moth-testing
dr-xr-xr-x 2 kitzeslab kitzeslab 4096 May 15 18:32 MSD-0026-test
dr-xr-xr-x 5 kitzeslab kitzeslab 4096 May 16 10:05 nips4b
```

## Manage R

Manage installation using R's package manager, through the R command line interpreter, e.g.:

```
$ R
> install.packages("spatstat")
> update.packages()
```
