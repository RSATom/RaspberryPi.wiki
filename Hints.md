## Disable password authentication
In `/etc/ssh/sshd_config` set:
* `ChallengeResponseAuthentication no`
* `PasswordAuthentication no`

### Enable ssh access

Create empty `ssh` file on `boot` partition.
### Copy ssh key
`sshpass -p "raspberry" ssh-copy-id pi@raspberrypi`

## Create user without ability login by password
`sudo adduser --disabled-login --gecos "" user`

## Disable user login by password
`passwd -l user`

## Rotate screen on Official Raspberri Pi Touchscreen
Add `lcd_rotate=2` to `/boot/config.txt`