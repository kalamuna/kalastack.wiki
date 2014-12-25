## Start Kalastack

Don't start the box in Virualbox, but instead, from within the kalastack codebase 
use the command line to spin up the stack:
````bash
$ cd ~/kalastack
$ vagrant up
````

## Access your webserver
You should now be able to access http://start.kala in your browser!

## ssh into your server
From within ~/kalastack, issue:
````bash
$ cd ~/kalastack
$ vagrant ssh
````

## Spin down the box with:
````bash
$ cd ~/kalastack
$ vagrant halt
````
