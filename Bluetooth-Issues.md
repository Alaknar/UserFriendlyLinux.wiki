# Bluetooth device connection failing

[source](https://askubuntu.com/questions/1235456/issues-with-bluetooth-mouse-in-ubuntu-20-04)

## Solution

`sudo nano /etc/default/grub`

Completely replace line:

    GRUB_CMDLINE_LINUX_DEFAULT="quiet splash"

With:

    GRUB_CMDLINE_LINUX_DEFAULT="quiet splash btusb.enable_autosuspend=n usbcore.autosuspend=-1 usbcore.autosuspend_delay_ms=-1"

Ctrl+X -> Y to save and exit.

Run `sudo update-grub`.

***

# Bluetooth drivers loading slowly

Bluetooth devices taking a couple of seconds after logging in to start working.

## Solution

[Thanks to /u/floofly on r/linux4noobs for this!](https://www.reddit.com/r/linux4noobs/comments/1k9rapk/comment/mpgfifn/)

> Assuming you're using systemd as you innit system. The following will change it so your bluetooth will initialise before the GUI.
>
> `sudo systemctl edit bluetooth.service`
>
> change:
>
>     [Unit]
>     
>     Before=graphical.target

## Noob friendly

### Is my innit system systemd?

Run `systemctl --version` in Terminal. First line should read something like `systemd 257 (257.5-2-arch)`. If it says `systemd`, it's `systemd`.

### How to make the change?

Run `sudo systemctl edit bluetooth.service` in Terminal. You'll see something like this:

```
### Editing /etc/systemd/system/bluetooth.service.d/override.conf
### Anything between here and the comment below will become the contents of the drop-in file



### Edits below this comment will be discarded


### /usr/lib/systemd/system/bluetooth.service
# [Unit]
# Description=Bluetooth service
# Documentation=man:bluetoothd(8)
# ConditionPathIsDirectory=/sys/class/bluetooth
```

Make it look like this:

```
### Editing /etc/systemd/system/bluetooth.service.d/override.conf
### Anything between here and the comment below will become the contents of the drop-in file

[Unit]

Before=graphical.target

### Edits below this comment will be discarded


### /usr/lib/systemd/system/bluetooth.service
# [Unit]
# Description=Bluetooth service
# Documentation=man:bluetoothd(8)
# ConditionPathIsDirectory=/sys/class/bluetooth
```