# RHEL

## User

Add to sudoers

`usermod -a -G wheel [username]`

Allow ssh access

Add `+:[username]:ALL` to
`/etc/security/access.conf`