Kalastack uses NFS to share website directories between the host computer and the box.

The location of these files will be different depending on which machine
you are working on.

| Files         | Host                | Box            |
|---------------|---------------------|----------------|
| Vagrant Files | ~/kalastack/        | /vagrant/      |
| Website Files | ~/kalabox/www/SITE/ | /var/www/SITE/ |