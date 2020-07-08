Table of contents:

* [SSH into `robin`](#ssh-into-robin)
* [Access `robin` GUI](#access-robin-gui)
* [Access `phoebe` GUI](#access-phoebe-gui)
* [Configure an SSH alias](#configure-an-SSH-alias)
* [Configure an SSH keypair](#configure-an-SSH-keypair)
* [Configure an SSH keypair for the cluster](#configure-an-SSH-keypair-for-the-cluster)
* [Cluster usage notes](#cluster-usage-notes)
* [Mount network hard drive to personal computer](#mount-network-hard-drive-to-personal-computer)

## SSH into `robin`: 
Our lab Mac server, `robin`, can be used for data storage and small analyses. If you don't already have an account, create one by logging into your Pitt computing account while physically sitting at `robin` (not via SSH).

We will also have to ask for you to be added to the JMR-USER VPN role.

To SSH, 
1. Get onto the JMR-USER VPN using Pulse Secure. (You'll have to select the JMR-USER role.) :

   * Download Pulse Secure
   * Make a new connection named "Pitt VPN" with server `sremote.pitt.edu`.
   * Connect to the connection. Read the instructions on which secondary password to use for Duo authentication
   * Enter your Pitt username and password.
   * Select the JMR-USER Lab role after completing the Duo login
   
2. SSH into `robin` with the lab username:

        ssh <username>@robin.<rest of domain name>

3. Enter your password for your account on `robin` when prompted.

## Access `robin` GUI

You can log into the graphical interface of our Mac computer, Robin, remotely. On a Mac machine, e.g. your laptop:

* Log into Pulse Secure
* Open Finder
* Open "Connect to Server" dialogue (press CMD+K or navigate menus: Go > Connect to Server)
* Enter in `vnc://robin.<rest of domain name>` and press "Connect"
* In the dialog box that appears, enter the name and password of whatever account you want to use
* This will open up a program called "Screen Sharing" where you can use your mouse and keyboard to interact with Robin as if you are sitting in front of it.

Some things to keep in mind:
* This will allow you to control the screen on the Robin desktop in 103 Clapp. If the monitor is turned on it will look like a ghost is using the computer--and anyone in 103 Clapp could see what you are doing!
* If one user account is using the screen on the desktop and another account tries to log in, the screen sharing program will notify you. In that case, select the “log in as yourself” option in the notification box, and a new screen will be created that doesn’t show up on the desktop.
* For security, it is good practice to log out when you are finished with the Robin GUI. To log out, literally log out on the shared screen itself, e.g. click on the Apple menu on the screen share > Log out. It's not enough to just close the screen sharing program. For some tasks it may not be possible or desirable to log out (e.g. running a program in the background). In that case, just lock your screen using the "Lock screen" option in the Apple menu.

## Access `phoebe` GUI

You can log into the graphical interface of our Windows computer, Phoebe, remotely. On a Mac machine, e.g. your laptop:

1. Open the Mac App Store and search for Microsoft Remote Desktop
2. Install Microsoft Remote Desktop 10
3. Connect to your JMR-USER Pulse Secure role
4. Open Microsoft Remote Desktop
5. Open Connections > Add PC and use the following settings:
   * PC name: the IP address of Robin
   * Friendly name: anything (e.g. Phoebe)
6. Click "add" then double click on the computer icon to connect. Ignore any warnings that might pop up.
7. Log out of your account when you are finished to close the window

## Configure an SSH alias
If the idea of typing in a long address every time you SSH doesn't excite you, it's easy to set up a simple SSH alias so that you can log in with the command `ssh robin`.

1. Open (or create) an SSH config file, `~/.ssh/config` on your local machine (i.e. the one you're sitting at). Use whatever text editor you're familiar with, or `nano` if you're not sure what to use.

        nano ~/.ssh/config

2. Insert these lines with your own Pitt username after `User`, and the correct domain name for HostName. Note that each indented line must be tabbed, not spaced

        Host robin
                HostName %h.<rest of domain name>
                ForwardX11 yes
                ForwardX11Trusted yes
                Compression yes
                User <username>


3. Now write your file and exit back to the terminal.

### Configure an SSH keypair
If you also don't want to type in a password every time you log in, you can set up an automatic login from your personal laptop using a keypair. (Only do this if you're certain your personal computer is secure!)

1. If you don't already have one, generate a keypair by running this command, then pressing `return` 3x:

        ssh-keygen

2. Mac users: install [Homebrew](https://brew.sh/) if you haven't already 

3. Install `ssh-copy-id`, then use it to copy the public key to your home directory on the remote machine

        brew install ssh-copy-id
        ssh-copy-id -i ~/.ssh/id_rsa.pub robin
        
4. Type your account password when prompted

Now you can login by simply typing `ssh robin`.

## Configure an SSH keypair for the cluster
The [Center for Research Computing](https://crc.pitt.edu/) has several clusters. We use the `h2p` cluster located at `h2p.crc.pitt.edu`. You need to be added to the cluster before you can access it.

1. Connect to the VPN for this also--just use the JMR-USER role.

2. SSH with your Pitt username at `h2p.crc.pitt.edu`, e.g.:

        ssh abc123@h2p.crc.pitt.edu

3. Enter your Pitt password when prompted.

4. Set up an SSH alias, if desired. Follow the instructions in the previous section but add these additional lines to your config file (with your own username):

        Host h2p
                HostName %h.crc.pitt.edu
                ForwardX11 yes
                ForwardX11Trusted yes
                Compression yes
                User abc123        

5. Log in to your `h2p` account, e.g.

        ssh h2p

6. Create a new keypair (& press "enter" 3x to go through the steps of creating it)

        ssh-keygen

7. Append the new public key to the list of authorized keys

        cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys

## Cluster usage notes
Set yourself up a storage directory on the cluster. Make a personal storage directory with your Pitt username within `/bgfs/jkitzes`:

        mkdir /bgfs/jkitzes/abc123

You can check our lab's storage quota using `crc-squota.py`.

## Mount network hard drive to personal computer

You can mount a hard drive on the VPN (i.e., `rook`) such that you can access it as if it is a hard drive connected to your personal computer.

* Log into Pulse Secure
* Navigate to Finder > Go > Connect to Server 
* Use `ifconfig` on the desired device to find the IP address

<!-- ## Configuring Ethernet

Note: these instructions are now outdated. I'm keeping them here for posterity.

To configure internet on your computer, request an IP address by completing [this form](https://www.biology.pitt.edu/facilities/networking). 

Some tips on filling out this form: 
* The Ethernet Port Address is the 12-digit number on the wall port nearest your computer (it starts with "OCH").
* If your computer has a built-in Ethernet port, find the port's MAC address. Note that this is different from your computer's WiFi MAC address.
* If your computer does not have a built-in Ethernet port, you need an Ethernet adapter. Plug in your adapter and find its MAC address.
        * On an Apple computer, find the MAC address by opening the "Network Utility" program > clicking on "Info" > selecting the adapter in the drop-down menu. The "Hardware Address" listed here is the MAC address of your Ethernet port. -->
