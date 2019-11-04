# Users

### Add to sudoers

`usermod -a -G wheel [username]`

https://www.howtogeek.com/50787/add-a-user-to-a-group-or-second-group-on-linux/

### Allow ssh access

* Check that `etc/ssh/sshd_config` -- PasswordAuthentication, PubkeyAuthentication are set to yes
* Add `+:[username]:ALL` to
`/etc/security/access.conf`

test with `ssh -vvv`

# Network config

### Allow access from within soton
```
sudo iptables -I INPUT -p tcp -m tcp --dport 80 -j ACCEPT
sudo iptables -I INPUT -p tcp -m tcp --dport 443 -j ACCEPT
```
### Save iptable rules

`sudo service iptables save`

https://github.com/Southampton-RSG/prosthetics/blob/master/docs/README_SERVER.md

# Software

### Python 3

* https://developers.redhat.com/blog/2018/08/13/install-python3-rhel/
