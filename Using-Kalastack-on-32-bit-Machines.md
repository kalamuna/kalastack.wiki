By default, Kalastack installs a 64-bit virtual machine, which won't work if your host machine is 32-bit. To use Kalastack on a 32-bit host, run the following command *before* following the other installation steps:

```bash
vagrant box add kalabox http://files.vagrantup.com/precise32.box
```
