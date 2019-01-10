# Box data upload

Use Box's FTP server & FileZilla to upload data to the cloud.

### Create a Box external password

* Sign in at https://pitt.app.box.com
* Click on your icon in the top-right corner and navigate to Account Settings
* Under "Authentication" add an external password to use in place of Single Sign On > click "Save Changes"

### Set up FileZilla

* Download FileZilla Client from https://filezilla-project.org/
* Open FileZilla and find the "QuickConnect" bar near the top of the window
* Complete the "QuickConnect" fields as follows:
   - Host: `ftp.box.com`
   - Username: `yourusername@pitt.edu`
   - Password: `your-external-password`
   - Port: We use `21`. See [Box's page about FTP](https://community.box.com/t5/Upload-and-Download-Files-and/Using-Box-with-FTP-or-FTPS/ta-p/26050) for more information.
* Click the "QuickConnect" button and wait for the connection to establish

### Use FileZilla & troubleshoot

* Your local filesystem appears in the left window; the Box filesystem appears on the right
* To transfer files from local to remote, navigate on both the local and remote filesystems to the desired source & destination folders. Drag the files/folders from the local filesystem, and drop them to the desired containing folder on your Box filesystem. 
* After your transfer is complete, check the "Failed Transfers" tab. If any transfers failed, right click and select "Reset & requeue all" 
* More troubleshooting tips are available on the [Box website](https://community.box.com/t5/Upload-and-Download-Files-and/Using-Box-with-FTP-or-FTPS/ta-p/26050)