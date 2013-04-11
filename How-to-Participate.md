[more coming soon]
_just a collection of loose notes at the momemnt_

##Building

as outlined in the readme, you can build the kalabox with
````bash
vagrant up kalabox --provision-with=shell,puppet_server
````
but if you run into problems, destroy the box

````bash
vagrant destroy kalabox
````
then [enable vagrant's debugger](http://docs.vagrantup.com/v2/debugging.html) on *nix with:

````bash
$ VAGRANT_LOG=info vagrant up
````


##Pantheon integration

if you want to test pantheon integration, you will need to make sure that your kalabox SSH key is associated with your account. Be aware that every time you rebuild the box, a new SSH key will be generated.
