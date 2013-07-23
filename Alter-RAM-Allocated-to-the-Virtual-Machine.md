By default, the virtual machine will use 2GB of RAM. If this is too much for your machine, you can lower the RAM allocated to the VM. Doing so may help performance if your machine has 4GB of RAM or less. To do so, locate the following line in the file *Vagrantfile* in the root directory of the Kalastack codebase you downloaded:
```
vb.customize ["modifyvm", :id, "--memory", "2048"]
```
Here, you can change the default value of "2048" to something lower, such as 1024 if you wish the VM to use 1GB of RAM.