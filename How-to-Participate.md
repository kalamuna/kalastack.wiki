_just a collection of notes at the moment_

You may be interested in the [Proviso](https://github.com/proviso/proviso/wiki/Design-Goals-DRAFT) community project, which will extend the efforts of kalastack with broader scope:

> Proviso aims to be an SDK+API to provision platform-independent local VMs for Drupal development. The project seeks to develop an extensible framework and ecosystem for developers to achieve parity with multiple production deployment targets, as well as a one-click installer control panel that makes advanced local development accessible.

##Building

as outlined in the [readme](https://github.com/kalamuna/kalastack/blob/2.x/README.md), you can build the kalabox with
````bash
$ vagrant plugin install vagrant-hostsupdater
$ vagrant plugin install vagrant-vbguest
$ vagrant up
````
but if you run into problems, destroy the box

````bash
$ vagrant destroy
````
then [enable vagrant's debugger](http://docs.vagrantup.com/v2/debugging.html) on *nix with:

````bash
$ VAGRANT_LOG=info vagrant up
````
and try to build the box from the local configuration, instead of calling the puppet server:
````bash
$ vagrant up --provision-with=puppet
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
Kalastack will forward your host's SSH key into the box. This will let you connect to any Pantheon, github or other SSH services that you are currently connecting to on your host. 
If you don't currently have a SSH key set up on your host you can generate one by running from the command line.

```bash
$ ssh-keygen
```

Once this is done you will want to make sure you add your public key to whatever service you are attempting to SSH into. 
You can view it for copy/paste by running the following on your host machine.

```bash
$ cat ~/.ssh/id_rsa.pub
```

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
$ vagrant up --provision-with=puppet
````
If your local change works, pull, commit it upstream  
ssh into kalabox and run the puppet command, to pull your  from the manifests in the dev environment:
````bash
$ sudo puppet agent --verbose --test --pluginsync --server kalabox.kalamuna.com --environment prod
````
### Huboard

currently evaluating Huboard, an experimental agile board integration with github at: http://huboard.com/kalamuna/kalastack/board 