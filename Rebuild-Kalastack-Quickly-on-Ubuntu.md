Sometimes it happens where your stack just doesn't work right anymore.  Weird glitchy errors happen and it is better to just start over the fight it.  Do not fret, with this method all you need to do is re-download your Databases.  See Database section at bottom as well regarding the DBs.  Just follow these steps and you will be back up and running within an hour.
Step-by-step guide
In your broken / glitchy Kalastack
vagrant ssh into your soon to be ex Kalastack (if you still can, which you should)
Run these commands

<code>$ cp -rf /etc/drush/ /var/www</code><br>
<code>$ cp -rf /etc/kalastack/ /var/www</code>

exit and vagrant halt your soon to be ex-kalastack
Then run these commands:

<code>$ cd ~/</code><br>
<code>$ git clone https://github.com/kalamuna/kalastack.git kalastack-new</code><br>
<code>$ cd kalastack-new</code><br>
<code>$ vagrant plugin install vagrant-hostsupdater</code><br>
<code>$ vagrant up</code><br>
<code>$ vagrant ssh</code><br>

Now inside your new shiny kalastack run these commands:

<code>$ sudo rm -rf /etc/drush</code><br>
<code>$ sudo rm -rf /etc/kalastack</code><br>
<code>$ mv /var/www/drush /etc</code><br>
<code>$ mv /var/www/kalastack /etc</code><br>
<code>$ chown -R vagrant:vagrant /etc/drush</code><br>
<code>$ chown -R vagrant:vagrant /etc/kalastack</code><br>
<code>$ chmod -R 777 /etc/drush</code><br>
<code>$ chmod -R 777 /etc/kalastack</code><br>

Now your stack is almost there, i would then run these:

<code>$ git config --global user.name "Your Name"</code><br>
<code>$ git config --global user.email youremail@example.com</code><br>
<code>$ drush pauth</code><br>
<code>$ drush ta</code><br>

Now lets get xdebug working right with Ubuntu based configs, copy and replace the text in each .ini with the text below:<br>
<code>$ sudo nano /etc/php5/fpm/conf.d/xdebug.ini</code><br>
<code>$ sudo nano /etc/php5/cli/conf.d/xdebug.ini</code><br>
 
Replace each .ini with:<br>
<code>zend_extension=/usr/lib/php5/20090626/xdebug.so</code><br>
<code>xdebug.remote_enable=On</code><br>
<code>xdebug.remote_host=host.kala</code><br>
<code>xdebug.remote_port=9001</code><br>
<code>xdebug.remote_handler=dbgp</code><br>
<code>xdebug.remote_mode = req</code><br>
<code>xdebug.remote_log = "/var/log/xdebug.log"</code><br>
<code>xdebug.remote_autostart = 1</code><br>

_Note: I would check your /usr/lib/php5/ folder to make sure the number folder is correct where the xdebug.so for your stack_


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


