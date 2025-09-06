# Secondary SSD not mounting on startup

In Terminal run:

`lsblk -o PATH,LABEL,SIZE,RO,TYPE,MOUNTPOINT,UUID,MODEL`

To display a list of all mount points. Locate the physical device by checking MODEL, SIZE and LABEL, then note the UUID.

Run:

`sudo nano /etc/fstab`

Add the following:

    UUID=[uuid] $mountpoint ext4 defaults 0 0

Ctrl+X -> Y to save and exit.

Reboot the computer. The drive should be mounted.