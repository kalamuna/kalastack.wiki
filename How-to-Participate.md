_just a collection of notes at the moment_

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

if you want to test pantheon integration, you will need to make sure that your kalabox SSH key is associated with your account. Kalabox [uses Vagrant to forward your native OS's SSH key](http://docs.vagrantup.com/v2/vagrantfile/ssh_settings.html).


rename pantheon.aliases.drushrc.php to aliases.drushrc.php and put it in /kalabox/drush/
