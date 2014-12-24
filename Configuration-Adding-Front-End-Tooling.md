Currently, Kalastack doesn't come with front end tooling like 
`grunt`, `bower`, `sass`, `compass` and `yo` 
installed by default as it would add significantly 
extra time to download even for those who don't use it. 
If you want to utilize these things on your box, 
navigate to your Kalastack directory in the command prompt and 
follow these steps:

###Installing The Goods
Halt the box if its running:
```bash
$ vagrant halt
```
Set the KALABOX_FRONTEND environmental variable on the command line and run vagrant up
```bash
$ export KALABOX_FRONTEND=TRUE
$ vagrant up --provision
$ unset KALABOX_FRONTEND
```

##Testing Stuff
To ssh into your server, from within ~/kalastack, issue:
```bash
$ vagrant ssh
```

and then play around 

```bash
$ node -v
$ npm -v
$ grunt -v
$ ruby -v
$ gem -v
$ compass -v
```

You've got things!