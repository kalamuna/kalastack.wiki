[more coming soon]
_just a collection of loose notes at the momemnt_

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

if you want to test pantheon integration, you will need to make sure that your kalabox SSH key is associated with your account.