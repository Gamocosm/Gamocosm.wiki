## Basic info
Gamocosm tries to manage a lot of stuff.
Sometimes stuff goes wrong, whether it be non-deterministic factors outside of its control (e.g. Digital Ocean droplets not having network connectivity right away), and then it gets stuck in a bad state.
I'm trying to keep a list of problems encountered and how to fix them

## Gamocosm and Digital Ocean desynced
### Examples
- manually created a server on Digital Ocean
- when you click stop, Gamocosm says the server isn't running

### Notes
- The solution below should fix a lot of problems related to incorrect state. It's often worth trying if you have an issue and although it's a little troublesome, it should never make things worse

### Solution
1. Make sure you have a snapshot of the server on Digital Ocean
  - If your server is running:
    1. Go to Digital Ocean's control panel
    1. Stop the server
    1. Create a snapshot of the server (name doesn't matter)
  - If your server is not running, then you should have a snapshot; **Gamocosm never deletes snapshots unless it's successfully started the server**
1. If your server was running, delete it after creating a snapshot
1. Go to the Gamocosm servers page, and scroll down to the "Digital Ocean" section
1. Click "refresh cache", find the snapshot and copy the ID
1. Go to Gamocosm's control panel for your server
1. Go to the "Advanced" tab
   - Delete everything in the "pending operation" field
   - Set the "Digital Ocean saved snapshot ID" to the one you copied
   - SSH port should be 4022 if you haven't changed it
   - Setup stage should be 5 (as of 2015 October 31) unless it's a newly created server, in which case it's probably easier to delete and recreate the server
   - Digital Ocean region slug and Digital Ocean size slug should be whatever you created it with
1. You should be able to click start and Gamocosm will start a server from the snapshot and be able to keep track of it

## Connection issues in the server log
### Examples
- stuff about "connection refused" in "setup server worker" when trying to start a server

### Notes
- If you've recently been creating/destroying servers on Digital Ocean, it seems sometimes it takes a while before it gets network connectivity (if at all)

### Confirmation
1. Try to SSH into your server; follow the instructions on the [FTP and SSH][1] wiki page
1. If you can SSH in, you're probably not having connection issues. Try rebooting the server from Gamocosm. If the problem persists, it's probably not this

### Solution
- I haven't found a way to "fix" the connectivity issues on Digital Ocean when creating/destroying multiple droplets in short succession besides waiting a few minutes and trying again (3-30 minutes, usually only a few minutes unless you've been creating/destroying *a lot* of servers recently)

[1]: https://github.com/Gamocosm/Gamocosm/wiki/FTP-and-SSH