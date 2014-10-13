I wanted to take a site that I was doing local dev on in a traditional lamp stack and move it to kalastack. This may have been self evident to some, but it wasn't to me so hopefully it helps somebody.

## Setting up a "blank" site

Create a new site using terminatur. From the command line once you `ssh` into the with stack.

```bash
cd /var/www
drush newsite playbox --profile=drupal7   
```

Then on your host machine you will want to add the following hosts entry to `/etc/hosts`

```bash
sudo echo "playbox.kala 1.3.3.7" >> /etc/hosts
```

This will set up your `vhosts` and `db` credentials but you will still need to grab your sites code, database and file assets. 

On Kalabox this all is also achieved by using the GREEN add icon on the dashboard.

## Place files

**Using Git**

From inside kalastack

```bash
cd /var/www
rm -rf playbox
git clone git@github.com:kalamuna/playbox.git playbox
```

You will want to replace git@github.com:kalamuna/playbox.git with your repo. 

Using the NFS share, place your files in `/var/www/` e.g. `/var/www/my-drupal-site`
## Create new nginx Virtual Server configuration
use vagrant to ssh into your vm and configure nginx to serve your site.

I kept looking in  `/etc/nginx/sites-available/` but kalastack site virtual server files should be put in `/etc/kalastack/vhosts/sites-available/` Copy an existing one and modify it appropriately. If there is no existing one use terminatur to create terminatur-newsite to create a test site and use that config as a template

## Restart nginx
`sudo nginx -s reload`

## Import your database
Import your database using phymyadmin at http://php.kala/.

_if you run into issues with upload size, edit_ `/etc/nginx/sites-available/phpmyadmin`

Don't forget to update your settings.php file following the example of a test site that you created using terminatur-newsite.

## Update your hosts file
Don't forget to edit `/etc/hosts` on your host machine.

## Check out your awesome vagrant based local dev site
Go to http://your_url.kala/ and voila