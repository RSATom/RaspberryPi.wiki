## Disable password authentication
In `/etc/ssh/sshd_config` set:
* `ChallengeResponseAuthentication no`
* `PasswordAuthentication no`

## Create user without ability login by password
`sudo adduser --disabled-login --gecos "" user`

## Disable user login by password
`passwd -l user`