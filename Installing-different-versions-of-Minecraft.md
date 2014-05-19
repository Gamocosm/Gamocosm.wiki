By default Gamocosm installs the latest version of vanilla Minecraft for you. Because Gamocosm and Digital Ocean give you full access to your servers, running a different version of Minecraft is easy! Before we start, make sure you can [FTP][1] or [SSH][2].

Note: Your home folder is `/home/mcuser`. This is sometimes abbreviated as a tilda (`~`). Your Minecraft folder is in `~/minecraft`.

Note: You should always back up your world before making changes.

## Instructions
1. Pause your server
1. Connect to your server with FTP or SSH. Your Minecraft server is located in `~/minecraft`
1. Backup your world
1. Delete `minecraft_server-run.jar` and any other files/folders you want to reset (delete your world folder if you want to create a new one)
1. Upload the new Minecraft jar file, and name it to `minecraft_server-run.jar`
1. Resume your server

## Notes
You aren't limited to vanilla Minecraft; you can do this for any jar files, such as Technic and Feed the Beast.

[1]: How-to-FTP
[2]: How-to-SSH