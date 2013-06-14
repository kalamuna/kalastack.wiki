_just a collection of notes at the moment_

You may be interested in the [Proviso](https://github.com/proviso/proviso/wiki/Design-Goals-DRAFT) community project, which will extend the efforts of kalastack with broader scope:

> Proviso aims to be an SDK+API to provision platform-independent local VMs for Drupal development. The project seeks to develop an extensible framework and ecosystem for developers to achieve parity with multiple production deployment targets, as well as a one-click installer control panel that makes advanced local development accessible.

##Building

as outlined in the [readme](https://github.com/kalamuna/kalastack/blob/2.x/README.md), you can build the kalabox with
````bash
$ vagrant up kalabox --provision-with=shell,puppet_server
````
but if you run into problems, destroy the box

````bash
$ vagrant destroy kalabox
````
then [enable vagrant's debugger](http://docs.vagrantup.com/v2/debugging.html) on *nix with:

````bash
$ VAGRANT_LOG=info vagrant up
````
and try to build the box from the local configuration, instead of calling the puppet server:
````bash
$ vagrant up kalabox --provision-with=shell,puppet
````

**NOTE** that rebuilding the box with the local or remote puppet configurations will generate a new .ssh key. So, either stash the existing key:
````bash
$ cp -r  /home/vagrant/.ssh /var/www/ssh.bak
````
or use the key [from your home directory](https://github.com/kalamuna/kalastack/wiki/_preview#ssh-key)

### Tips for Installing on Ubuntu Linux
(Tested on 12.10)
* Make sure you install Vagrant from vagrantup.com, not apt-get, so you get the required version: [http://downloads.vagrantup.com/tags/v1.1.2](http://downloads.vagrantup.com/tags/v1.1.2)
* For NFS file sharing, install nfs-common:
````
$ sudo apt-get install nfs-common
````
* And nfs-kernel-server:
````
$ sudo apt-get install nfs-kernel-server
````

##Start/Stop

Don't start the box in Virualbox, but instead, from within the kalastack codebase use the command line to spin up the stack:
````bash
$ vagrant up --no-provision
````
and log in via:
````bash
$ vagrant ssh 
````
and spin down the box with:
````bash
$ vagrant halt
````
##Pantheon integration

###.ssh key
if you want to test pantheon integration, you will need to make sure that your kalabox SSH key is associated with your account. Kalabox will very soon [use Vagrant to forward your native OS's SSH key](http://docs.vagrantup.com/v2/vagrantfile/ssh_settings.html), but for now you need to manually copy your ssh key into the box. You will need to redo this EVERY TIME you recreate the box (for now).

Logged into your host machine shell:
````bash
$ cp -r ~/.ssh ~/kalabox/www/.ssh
````
Then, log into the box and copy the keys:
````bash
$ vagrant ssh
$ cp -r /var/www/.ssh ~/.ssh
````



##Contributing new code


run latest installer
Fork the github project and check it out locally.
Add the original project as a remote. Here we call it "upstream".
````bash
$ git remote add upstream https://github.com/kalamuna/kalastack.git
````
see [github documentation](https://help.github.com/articles/fork-a-repo) for more on this.
pull down HEAD of 2.x branch from kalastack repo.
````command-line
$ git fetch upstream
# Fetches any new changes from the original repository
$ git merge upstream/master
# Merges any changes fetched into your working files
````
Issue a pull request.

update the vagrant box with new, local puppet manifests:
````bash
$ vagrant up kalabox --provision-with=puppet
````
If your local change works, pull, commit it upstream  
ssh into kalabox and run the puppet command, to pull your  from the manifests in the dev environment:
````bash
$ sudo puppet agent --verbose --test --pluginsync --server kalabox.kalamuna.com --environment prod
````
### Huboard

currently evaluating Huboard, an experimental agile board integration with github at: http://huboard.com/kalamuna/kalastack/board 