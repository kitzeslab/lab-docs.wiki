# Time machine-like

This option is used to back up home folders (`/home`), 
user settings (`/etc`), and
service configurations (`/srv`).

If we start storing important files elsewhere 
(e.g. we could throw helpful bash scripts in `/usr/local`)
this protocol should be updated to include those files.

We just use `duplicity`, an incremental backup manager that comes with Ubuntu.
It assumes that safety of data is paramount and that storage
is cheap--which is true for us. 

The command:

```
sudo duplicity --verbosity 8 --no-encryption --include-globbing-filelist /path/to/filelist!!! / file:///media/seagate/phoebe-backup/ > /home/kitzeslab/dup-dump.txt
```

TODO: make the globbing filelist
```
+ /home/ 
+ /etc/ 
+ /srv/ 
- **
```



# Box data backup
# Recovery protocol