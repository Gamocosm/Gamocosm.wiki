# What is FTP?
FTP is a protocol for transferring files between computers.
This is useful for uploading Minecraft server jars, Bukkit plugins, Forge mods, downloading world backups, and so on.

## FTP Client
To use FTP, you first need an FTP client. We recommend [FileZilla][1], which is open source, free, and cross-platform. You can download FileZilla from it's website (the download link will take you to SourceForge). On Linux, Filezilla is usually available from the official repositories, and you can get it from your package manager (`(sudo) apt-get install filezilla` or `(sudo) yum install filezilla`).

Note: Your home folder is `/home/mcuser`. This is sometimes abbreviated as a tilda (`~`). Your Minecraft folder is in `~/minecraft`.

Note: You should always back up your world before making changes

## Connecting
Your credentials, such as the user, host/ip address, port, and password are specified under the "FTP and SSH Access" tab on Gamocosm.

1. Click "File" -> "Site Manager", and then "New Site"
1. Fill in the information under the "General" tab using the credentials from Gamocosm. Make sure you choose the SFTP protocol. Ignore the other tabs
1. You may be prompted about a "fingerprint". Choose "Trust", but don't check "Always trust this host". Read more about fingerprints on the [SSH page][2]
1. You can now connect! Your Minecraft data is in the "minecraft" folder in your home directory

## Use
You now have two file explorers; the one of the left shows your computer's files, and the one on the right shows your server's files. Double click or drag to download/upload.

## Editing files
1. Download the file to your computer
1. Edit the file on your computer
1. Upload the file back, replacing the old version

## Important notes
- Do not rename/delete the "minecraft" folder
- Avoid changing files outside of your home directory. You may break components Gamocosm relies on to automate your server
- You should pause your server before editing files

[1]: https://filezilla-project.org
[2]: How-to-SSH