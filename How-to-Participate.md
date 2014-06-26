_just a collection of notes at the moment_

You may be interested in the [Proviso](https://github.com/proviso/proviso/wiki/Design-Goals-DRAFT) community project, which will extend the efforts of Kalastack with broader scope:

> Proviso aims to be an SDK+API to provision platform-independent local VMs for Drupal development. The project seeks to develop an extensible framework and ecosystem for developers to achieve parity with multiple production deployment targets, as well as a one-click installer control panel that makes advanced local development accessible.

You may also be interested in the [Terminatur](https://github.com/kalamuna/terminatur)

##Building

as outlined in the [readme](https://github.com/kalamuna/kalastack/blob/3.x/README.md), you can build the Kalastack with
```bash
$ vagrant plugin uninstall vagrant-hostsupdater
$ vagrant plugin install vagrant-hostsupdater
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

Don't start the box in VirtualBox, but instead, from within the Kalastack codebase use the command line to spin up the stack:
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
and restart:
```bash
$ vagrant reload # This is not recommended at this time you should probably do this instead:
$ vagrant halt
$ vagrant up
```

##Pantheon integration

If you don't know anything about SSH keys you are in luck! Kalastack now runs the [Terminatur](https://github.com/kalamuna/terminatur) which makes it really to set up and use SSH keys with Pantheon.
Please consult the [Terminatur Documentation](https://github.com/kalamuna/terminatur) for instructions.

##Developing with Kalastack
run latest installer
Fork the github project and check it out locally.
Add the original project as a remote. Here we call it "upstream".
```bash
$ git remote add upstream https://github.com/kalamuna/kalastack.git
```
see [github documentation](https://help.github.com/articles/fork-a-repo) for more on this.
pull down HEAD of 3.x branch from Kalastack repo.
```command-line
$ git fetch upstream
# Fetches any new changes from the original repository
$ git merge upstream/master
# Merges any changes fetched into your working files
```

To test you changes update the vagrant box with new, local puppet manifests:
```bash
$ vagrant up
```
If your local change works, pull, commit it upstream and issue a pull request. If your pull request is
merged into the repo you can try out the development version of Kalastack:
```bash
$ export KALABOX_DEV=TRUE #this will tell vagrant to pull HEAD
$ vagrant up
```
If you are having problems and want to send error reports to our remote Foreman you can do. This will pull from the latest dev of Kalastack.
```bash
$ export KALABOX_REMOTE=TRUE #this will tell vagrant to send reports to the puppet master
$ vagrant up
```

When a new version of Kalastack is released your changes should be in the puppet server provided they were merged in.

unset your KALABOX_REMOTE or KALABOX_DEV var to switch vagrant back to puppet server mode :
```bash
$ unset KALABOX_DEV
$ unset KALABOX_REMOTE
$ vagrant up
```
### Huboard

currently evaluating Huboard, an experimental agile board integration with github at: http://huboard.com/kalamuna/kalastack/board 