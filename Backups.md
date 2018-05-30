# Time machine-like

This option is used to back up home folders (`/home`), 
user settings (`/etc`), and
service configurations (`/srv`).

If we start storing important files elsewhere 
(e.g. we could throw helpful bash scripts in `/usr/local`)
this protocol should be updated to include those files.

Right now, we're also storing a ton of extra data in our home
folders... we may want to revise that as time goes on.

### Setting up Back In Time
We'll use [Back In Time](https://github.com/bit-team/backintime)
for our incremental backups of home folders.

**Install** using
```
sudo add-apt-repository ppa:bit-team/stable
sudo apt-get update
sudo apt-get install backintime-qt4
```

Set up backups:


# Box data backup
# Recovery protocol