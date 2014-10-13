Sometimes it happens where your stack just doesn't work right anymore.  Weird glitchy errors happen and it is better to just start over the fight it.  Do not fret, with this method all you need to do is re-download your Databases.  See Database section at bottom as well regarding the DBs.  Just follow these steps and you will be back up and running within an hour.
Step-by-step guide
In your broken / glitchy Kalastack
vagrant ssh into your soon to be ex Kalastack (if you still can, which you should)
Run these commands

<code>$ cp -rf /etc/drush/ /var/www</code><br>
<code>$ cp -rf /etc/kalastack/ /var/www</code>

exit and vagrant halt your soon to be ex-kalastack
Then run these commands:

`$ cd ~/
$ git clone https://github.com/kalamuna/kalastack.git kalastack-new
$ cd kalastack-new
$ vagrant plugin install vagrant-hostsupdater
$ vagrant up
$ vagrant ssh`

Now inside your new shiny kalastack run these commands:
`$ sudo rm -rf /etc/drush`
`$ sudo rm -rf /etc/kalastack`
`$ mv /var/www/drush /etc`
`$ mv /var/www/kalastack /etc`
`$ chown -R vagrant:vagrant /etc/drush`
`$ chown -R vagrant:vagrant /etc/kalastack`
`$ chmod -R 777 /etc/drush`
`$ chmod -R 777 /etc/kalastack`

Now your stack is almost there, i would then run these:
`$ git config --global user.name "Your Name"`
`$ git config --global user.email youremail@example.com`
`$ drush pauth`
`$ drush ta`

Now lets get xdebug working right with Ubuntu based configs, copy and replace the text in each .ini with the text below:
`$ sudo nano /etc/php5/fpm/conf.d/xdebug.ini`
`$ sudo nano /etc/php5/cli/conf.d/xdebug.ini`
 
Replace each .ini with:
zend_extension=/usr/lib/php5/20090626/xdebug.so
xdebug.remote_enable=On
xdebug.remote_host=host.kala
xdebug.remote_port=9001
xdebug.remote_handler=dbgp
xdebug.remote_mode = req
xdebug.remote_log = "/var/log/xdebug.log"
xdebug.remote_autostart = 1

I would check your /usr/lib/php5/ folder to make sure the number folder is correct where the xdebug.so for your stack

Re-install Grunt with this article HERE
Re-install Ruby / Compass with this article HERE
That's it, you are back up and running.  All that is left to do is re-grab your databases for your instances.  See the Database section below for your method of preference.  You can keep your old VM Kalastack around if you need to go back in for some reason.  I usually keep mine for about a week then destroy it.

DATABASES
You have 2 routes with your old databases, depending on how quickly you need to get up and running.  I personally prefer just to grab them again from Pantheon.  Here are the 2 ways of doing this.
Using your Old Databases.
In your old broken kalastack, you can grab the dbs you need like this:
drush sql-dump > /var/www/dbname.sql
Rinse and repeat for as many as you would like
Then in your new stack, go to http://php.kala and recreate the databases by clicking the database tab, then add your databases like sitename_kala
go to your stack and in your instance run drush sql-cli < /var/www/dbname.sql

Using Pantheon
go into each of your instances and run drush pulldata sitename.dev
This takes a little longer, then the above method.


