# Time machine-like

This option is used to back up home folders (`/home`), 
user settings (`/etc`), and
service configurations (`/srv`).

If we start storing important files elsewhere 
(e.g. we could throw helpful bash scripts in `/usr/local`)
this protocol should be updated to include those files.

We just use Deja Dup, the standard backup manager for Ubuntu.
It assumes that safety of data is paramount and that storage
is cheap--which is true for us. 

Deja Dup backs up to `/media/seagate/phoebe-backups/`. 
It is set to restore without a password, since we don't store
any sensitive data on `phoebe`.

# Box data backup
# Recovery protocol