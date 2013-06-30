_just a collection of notes at the moment_

You may be interested in the [Proviso](https://github.com/proviso/proviso/wiki/Design-Goals-DRAFT) community project, which will extend the efforts of kalastack with broader scope:

> Proviso aims to be an SDK+API to provision platform-independent local VMs for Drupal development. The project seeks to develop an extensible framework and ecosystem for developers to achieve parity with multiple production deployment targets, as well as a one-click installer control panel that makes advanced local development accessible.

##Building

as outlined in the [readme](https://github.com/kalamuna/kalastack/blob/2.x/README.md), you can build the kalabox with
```bash
$ vagrant plugin install vagrant-hostsupdater
$ vagrant plugin install vagrant-vbguest
$ vagrant up
```
but if you run into problems, destroy the box

```bash
$ vagrant destroy
```
then [enable vagrant's debugger](http://docs.vagrantup.com/v2/debugging.html) on *nix with:

```bash
$ VAGRANT_LOG=info vagrant up
```

##Start/Stop

Don't start the box in Virualbox, but instead, from within the kalastack codebase use the command line to spin up the stack:
```bash
$ vagrant up
```
and log in via:
```bash
$ vagrant ssh 
```
and spin down the box with:
```bash
$ vagrant halt
```
##Reprovisioning vs updating
If you want to adjust your local configurations and test, and do not want to pull down and revert to the definitions provided by the puppet server, you must set an enviromental variable:
```bash
$ export KALABOX_DEV=TRUE
$ vagrant up
```
And, to use the definitions provided upstream again:
```bash
$ unset KALABOX_DEV # only if previously exported
$ vagrant up
```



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

##Developing with Kalastack
run latest installer
Fork the github project and check it out locally.
Add the original project as a remote. Here we call it "upstream".
```bash
$ git remote add upstream https://github.com/kalamuna/kalastack.git
```
see [github documentation](https://help.github.com/articles/fork-a-repo) for more on this.
pull down HEAD of 2.x branch from kalastack repo.
```command-line
$ git fetch upstream
# Fetches any new changes from the original repository
$ git merge upstream/master
# Merges any changes fetched into your working files
```

To test you changes update the vagrant box with new, local puppet manifests:
```bash
$ export KALABOX_DEV=TRUE #this will tell vagrant to use the local files
$ vagrant up
```
If your local change works, pull, commit it upstream and issue a pull request. When a new version of kalastack is released your changes should be in the puppet server provided they were merged in.

unset your KALABOX_DEV var to switch vagrant back to puppet server mode :
```bash
$ unset KALABOX_DEV
$ vagrant up
```
### Huboard

currently evaluating Huboard, an experimental agile board integration with github at: http://huboard.com/kalamuna/kalastack/board 