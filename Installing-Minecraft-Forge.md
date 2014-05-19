By default Gamocosm installs the latest version of vanilla Minecraft for you. Because Gamocosm and Digital Ocean give you full access to your servers, running a different version of Minecraft is easy! Before we start, make sure you can [FTP][1] or [SSH][2].

Note: Your home folder is `/home/mcuser`. This is sometimes abbreviated as a tilda (`~`). Your Minecraft folder is in `~/minecraft`.

Note: You should always back up your world before making changes

## Prerequisites
- Installer version of Minecraft Forge ([downloads][1])

## Instructions for FTP
1. Run the Forge installer on your computer, and choose "Install server". The installer will add a `forge-<version>-universal.jar` and `minecraft_server.<version>.jar` in the folder you chose.
1. Pause your server
1. Connect to your server
1. Backup your world
1. Delete `minecraft_server-run.jar` and any other files/folders you want to reset (delete your world folder if you want to create a new one)
1. Upload the Forge and vanilla Minecraft jars into your Minecraft folder
1. Rename the Forge jar to `minecraft_server-run.jar`
1. Resume your server

## Instructions for SSH
1. Pause your server
1. Connect to your server
1. Backup your world
1. Delete `minecraft_server-run.jar` and any other files/folders you want to reset (delete your world folder if you want to create a new one)
1. In your Minecraft folder, run `java -jar forge-<version>-installer.jar --installServer`. This will add a `forge-<version>-universal.jar` and `minecraft_server.<version>.jar`
1. Rename the Forge jar to `minecraft_server-run.jar`
1. Resume your server

## Uploading mods
1. Pause your server
1. Connect to your server
1. In your Minecraft folder, create a `mods` folder if it doesn't already exist
1. Upload mods to this folder. Some mods require configuration, and the configuration is generated after you run the server once (resume, pause)

## Other notes
- [Forge wiki instructions][2]

[1]: http://files.minecraftforge.net/
[2]: http://www.minecraftforge.net/wiki/Installation/Universal