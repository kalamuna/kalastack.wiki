Sometimes it happens where your stack just doesn't work right anymore.  Weird glitchy errors happen and it is better to just start over then fight it.  Do not fret, with this method all you need to do is re-download your Databases.  See Database section at bottom as well regarding the DBs.  Just follow these steps and you will be back up and running within an hour.
Step-by-step guide
In your broken / glitchy Kalastack
vagrant ssh into your soon to be ex Kalastack (if you still can, which you should)
Run these commands

```bash
$ cp -rf /etc/drush/ /var/www
$ cp -rf /etc/kalastack/ /var/www
```

exit and vagrant halt your soon to be ex-kalastack

Then run these commands:

```bash
$ cd ~/
$ git clone https://github.com/kalamuna/kalastack.git kalastack-new
$ cd kalastack-new
$ vagrant plugin install vagrant-hostsupdater
$ vagrant up
$ vagrant ssh
```

Now inside your new shiny kalastack run these commands:

```bash
$ sudo rm -rf /etc/drush
$ sudo rm -rf /etc/kalastack
$ sudo mv /var/www/drush /etc
$ sudo mv /var/www/kalastack /etc
$ sudo chown -R vagrant:vagrant /etc/drush
$ sudo chown -R vagrant:vagrant /etc/kalastack
$ sudo chmod -R 777 /etc/drush
$ sudo chmod -R 777 /etc/kalastack
```

Now your stack is almost there, i would then run these:

```bash
$ git config --global user.name "Your Name"
$ git config --global user.email youremail@example.com
$ drush pauth
$ drush ta
```

Now lets get xdebug working right with Ubuntu based configs, copy and replace the text in each .ini with the text below:

```bash
$ sudo nano /etc/php5/fpm/conf.d/xdebug.ini
$ sudo nano /etc/php5/cli/conf.d/xdebug.ini
```
 
Replace each .ini with:<br>
zend_extension=/usr/lib/php5/20090626/xdebug.so<br>
xdebug.remote_enable=On<br>
xdebug.remote_host=host.kala<br>
xdebug.remote_port=9001<br>
xdebug.remote_handler=dbgp<br>
xdebug.remote_mode = req<br>
xdebug.remote_log = "/var/log/xdebug.log"<br>
xdebug.remote_autostart = 1<br>

_Note: I would check your /usr/lib/php5/ folder to make sure the number folder is correct where the xdebug.so for your stack_

Now, you can either install front end tools in two ways, automatically or manually (if you dont want them all) as below:
 
Read [THIS](https://github.com/kalamuna/kalastack/wiki/Adding-front-end-tooling) to install it all at once

### OR

Re-install Grunt with this article [HERE](https://kalamuna.atlassian.net/wiki/display/KALA/Install+Grunt+on+Ubuntu)

Re-install Ruby / Compass with this article [HERE](https://kalamuna.atlassian.net/wiki/pages/viewpage.action?pageId=23134210)


That's it, you are back up and running.  All that is left to do is re-grab your databases for your instances.  See the Database section below for your method of preference.  You can keep your old VM Kalastack around if you need to go back in for some reason.  I usually keep mine for about a week then destroy it.


# DATABASES

You have 2 routes with your old databases, depending on how quickly you need to get up and running.  I personally prefer just to grab them again from Pantheon.  Here are the 2 ways of doing this.

## Using your Old Databases.

In your old broken kalastack, you can grab the dbs you need like this:<br>
1. drush sql-dump > /var/www/dbname.sql<br>
2. Rinse and repeat for as many as you would like<br>
3. Then in your new stack, go to http://php.kala and recreate the databases by clicking the database tab, then add your databases like sitename_kala<br>
4. go to your stack and in your instance run drush sql-cli < /var/www/dbname.sql<br>

## Using Pantheon
go into each of your instances and run drush pulldata sitename.dev

This takes a little longer, then the above method.


