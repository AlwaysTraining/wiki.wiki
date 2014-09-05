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

## Sizing Hello World

### Create a container

Log in as root

`$ sudo su - root`

`$ mkdir -p tmp && cd tmp`

Copy a network configuration file, and edit eth0 to em0

`$ cp /usr/share/doc/lxc/examples/lxc-macvlan.conf .

`$ vi lxc-macvlan.conf`

Create the container

`$ /usr/bin/lxc-execute -n foo -f lxc-macvlan.conf /bin/bash`

Download [script](https://gist.github.com/AlwaysTraining/c7559694d4e16c4350bc) that will chew some cpu

Start your system monitor tool, and Now give it a test

`[root@alpha tmp]# time ./pi.py 4 100000000`

`You have 4 CPUs`

`Esitmated value of Pi::  3.141774`


`real	0m11.177s`

`user	0m39.702s`

`sys	0m1.348s`

Note in your system monitor, that you saw 4 cpu's get busy

Now go to a new shell on the host, and assure you can see the container

`$ sudo su -`

`$ lxc-ls`

`foo`

Cool, now view how many cpu's the foo container has

`$ lxc-cgroup --n foo cpuset.cpus`

`0-7`

Now set the cpu's to be lower

`$  lxc-cgroup --n foo cpuset.cpus "0-1"`

Now go back to your shell that has the container running, and run the pi script again

`[root@alpha tmp]# time ./pi.py 4 100000000`

`You have 4 CPUs`

`Esitmated value of Pi::  3.14151568`


`real	0m17.355s`

`user	0m33.572s`

`sys	0m0.957s`

Notice in the system monitor that only 2 cpu's (0, and 1) were busy


