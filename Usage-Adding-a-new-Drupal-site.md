On your host computer, `ssh` into the stack.
````bash
$ cd ~/kalastack
$ vagrant ssh
````
then inside your webserver, use drush to install an empty site.
In this example, the new site will be named `playbox`, 
replace this with the name of your own site.

```bash
$ cd /var/www
$ drush newsite playbox --profile=drupal7
# now exiting box
$ exit   
```

Then on your host machine you will want to add the following hosts entry to `/etc/hosts`

````bash
$ sudo echo "playbox.kala 1.3.3.7" >> /etc/hosts
````

