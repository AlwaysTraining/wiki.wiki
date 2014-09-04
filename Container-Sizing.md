## LXC

### Dependencies

Install packages

`sudo yum install lxc* libvirt*lxc*`

Disable selinux

`vim /etc/selinux/config && reboot`

### Create container

Start Virt manager, add LXC connection, start new application container, select all defaults


## cgroups

### Dependencies

`sudo yum install libcgroup-tools`

