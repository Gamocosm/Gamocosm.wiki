By default Gamocosm installs the latest version of vanilla Minecraft for you. Because Gamocosm and Digital Ocean give you full access to your servers, running a Bukkit server with plugins is easy! Before we start, make sure you can [FTP][1] or [SSH][2].

Note: Your home folder is `/home/mcuser`. This is sometimes abbreviated as a tilda (`~`). Your Minecraft folder is in `~/minecraft`.

Note: You should always back up your world before making changes

## Prerequisites
- CraftBukkit jar ([downloads][1])

## Instructions
1. Pause your server
1. Connect to your server
1. Backup your world
1. Delete `minecraft_server-run.jar` and any other files/folders you want to reset (delete your world folder if you want to create a new one)
1. Upload the Bukkit jar to your Minecraft folder, and rename it to `minecraft_server-run.jar`
1. Resume your server

## Installing plugins
1. Pause your server
1. Connect to your server
1. In your Minecraft folder, create a `plugins` folder if it doesn't already exist
1. Upload plugins to this folder. Some plugins require configuration, and the configuration is generated after you run the server once (resume, pause)

## Other notes
1. [Bukkit wiki instructions][2]

[1]: http://dl.bukkit.org/
[2]: http://wiki.bukkit.org/Setting_up_a_server