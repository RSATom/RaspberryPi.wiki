## Disable password authentication
In `/etc/ssh/sshd_config` set:
* `ChallengeResponseAuthentication no`
* `PasswordAuthentication no`

## Disable user login by password
`passwd -l user`