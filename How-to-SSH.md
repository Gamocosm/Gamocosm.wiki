# What is SSH?
SSH is a protocol that gives users remote shell access to a computer. Although Minecraft servers typically don't require SSH access, it is a very useful tool for system administrators.

Note: Your home folder is `/home/mcuser`. This is sometimes abbreviated as a tilda (`~`). Your Minecraft folder is in `~/minecraft`.

Note: You should always back up your world before making changes

## SSH Client
SSH is included on vanilla Unix/Linux systems. On OSX, open Terminal.app. On a Linux distro, open your terminal emulator (gnome-terminal, konsole, xterm, etc.).

On Windows, you need to download an SSH client. We recommend [PuTTY][1]. Download "putty.exe" somewhere convenient, such as your Desktop.

## Connecting
Your credentials, such as the user, host/ip address, port, and password are specified under the "FTP and SSH Access" tab on Gamocosm.

In your terminal, run `ssh -oStrictHostKeyChecking=no -oUserKnownHostsFile=/dev/null <user>@<host>`. If you leave out the two "-o" flags, SSH will ask you about a fingerprint. Type "yes" to continue, and SSH will save the fingerprint. If you restart your server, it will have another fingerprint, and you will have to remove the saved fingerprint from `~/.ssh/known_hosts` to continue. You can do this manually or run `sed -i "/<ip address>/d" ~/.ssh/known_hosts`. It is up to you which way you do it.

On Windows, start PuTTY and enter the host and port. Connect and PuTTY will also say something about fingerprints. Choose "yes", and enter the user, and password. The next time you connect after restarting your server, PuTTY will tell you that the fingerprint has changed; choose "yes" - this is expected.

If your server IP address changes, you may not get a warning about a changed fingerprint (although the SSH client will tell you about accepting a new fingerprint), because you are connecting to a new IP.

## Use
To upload files, you can use the scp (secure copy, transfer files over SSH): `scp <path/to/your/file> <user>@<host>:<path/to/remote/file>` (run this from your computer's terminal). Alternatively, you can download the directly from the server with wget: `wget -O <name/or/path/to/your/file> <url>`.

To download files from your server, run `scp <user>@<host>:<path/to/remote/file> path/to/local/file`.

To edit text files remotely, you can use a terminal based editor such as [vi][2]. You could download files, edit them locally, and upload them, but if you're going to do this it's probably easier to use FTP to download and upload files.

Windows users: there is a SCP client for Windows by the same person who made PuTTY, but you can do the same thing - upload, download, and edit files - using FTP.

## Important notes
- Do not rename/delete the "minecraft" folder
- Avoid changing files outside of your home directory. You may break components Gamocosm relies on to automate your server
- You should pause your server before editing files
- You are given sudo access, but again, please be careful what you do or you may break the server setup. You shouldn't need to change anything outside of the "minecraft" folder. Gamocosm is all open source, so you can see exactly how it works, and figure out what you can do.

## About SSH Fingerprints
SSH uses public and private key cryptography for secure data communication. A fingerprint is a short sequence of bytes used to verify a longer public key. When you stop your server, Gamocosm has to save it and destroy it. When you start a server, Gamocosm restores your server from the backup. However, the server will have a new fingerprint. That is why SSH clients will complain about the server having a different fingerprint.

[1]: http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html
[2]: http://en.wikipedia.org/wiki/Vi