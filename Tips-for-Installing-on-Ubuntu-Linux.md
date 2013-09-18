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

You may need to also set Kalastack to use NFS version 4 instead of 3. To do so, open the Vagrantfile and modify these lines from this:
```ruby
config.vm.synced_folder Dir.home + "/kalabox/www/", "/var/www/", :create => true, :nfs => true, :nfs_version => "3"
  config.vm.synced_folder Dir.home + "/kalabox/drush_aliases/", "/etc/drush/aliases/", :create => true, :nfs => true, :nfs_version => "3"
```
To this:
```ruby
config.vm.synced_folder Dir.home + "/kalabox/www/", "/var/www/", :create => true, :nfs => true, :nfs_version => "4"
  config.vm.synced_folder Dir.home + "/kalabox/drush_aliases/", "/etc/drush/aliases/", :create => true, :nfs => true, :nfs_version => "4"
```