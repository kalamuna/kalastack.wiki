(Tested on 12.10)

Make sure you install Vagrant from vagrantup.com, not apt-get, so you get the required version: http://downloads.vagrantup.com/tags/v1.2.2

For NFS file sharing, install nfs-common:
```bash
$ sudo apt-get install nfs-common
```

And nfs-kernel-server:
```bash
$ sudo apt-get install nfs-kernel-server
```