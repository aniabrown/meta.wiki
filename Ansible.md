## Different tasks for different OSs

```
# Setup/install tasks.
- include: setup-RedHat.yml
  when: ansible_os_family == 'RedHat'

- include: setup-Debian.yml
  when: ansible_os_family == 'Debian'
```

## Ask for sudo password

`ansible-playbook playbook.yml -i inventory.ini --ask-become-pass`

## Install ansible

Ubuntu:
`sudo apt install ansible`