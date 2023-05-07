## Write image to SD card
```
sudo dd bs=4M if=2020-02-05-raspbian-buster-lite.img of=/dev/sde conv=fsync status=progress
```

## Enable ssh access
Create empty `ssh` file on `boot` partition.

## Copy ssh key
`sshpass -p "raspberry" ssh-copy-id pi@raspberrypi`

## Disable password authentication
In `/etc/ssh/sshd_config` set:
* `ChallengeResponseAuthentication no`
* `PasswordAuthentication no`

## Create user without ability to login by password
`sudo adduser --disabled-login --gecos "" user`

## Disable user login by password
`passwd -l user`

## Rotate screen on Official Raspberri Pi Touchscreen
Add `lcd_rotate=2` to `/boot/config.txt`

## Fix `kmssink` GStreamer element on official Raspberry Pi Touchscreen
Switch GL driver:
* Launch `raspi-config`
* Open `Advanced Options` -> `GL Driver`
* Select `G2 GL (Full KMS)` and press `Ok`
* Press `Finish` and reboot

## Fix screen orientation on official Raspberry Pi Touchscreen after switching to GL driver
Add to the end of first line inside `/boot/cmdline.txt` following piece:
` video=DSI-1:800x600M,rotate=180`