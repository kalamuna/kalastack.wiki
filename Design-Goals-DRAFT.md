- multi-vendor support (Chef & Puppet)
- feature parity; single set of acceptance tests using [test-kitchen](https://github.com/opscode/test-kitchen#readme)
- Can be used to spin up local development environment, but also a proper cloud instance.
- Structured to be decomposable. For instance, development tools can be deployed when local, but easily excluded when spinning up a "real" server.
- Local development environment will be as close as possible to the cloud server, in particular with the hardened security measures of the cloud VM (ie. fail2ban, locking down root login, firewall rules, etc.)
- Ease of extension without requiring a fork, perhaps some way to include this project in a project that wraps or inherits from it
- Vagrantfile should aim to be as clean as possible, meaning that we should try to export complicated features or conventions into more general custom vagrant plugins.

### Possible candidate software/OS support

There is a great quora thread for discovering specs of different platform:

http://www.quora.com/Drupal-CMS/GetPantheon-vs-Omega8-vs-Acquia-pros-and-cons-of-each

- Acquia stack
  - Percona DB
  - Varnish
  - PHP-CGI
  - Apache
  - Solr
  - Memcache
- Pantheon stack
  - PHP-FPM
  - nginx
  - redis
  - solr
- Custom stack?
- Development tools
  - Drush
  - phpmyadmin
  - php_codesniffer
  - phpunit
  - xdebug
  - webgrind
  - ability to add drush extensions
  - ability to add vim extensions (hopefully via generic "your stuff" plugin mechanism)

### Projects of note

- http://drupal.org/project/vagrant
- https://github.com/xforty/vagrant-drupal
- https://github.com/manarth/oscar
- https://github.com/myplanetdigital/vagrant-ariadne
- https://github.com/zivtech/vagrant-development-vm
- http://drupal.org/project/quickstart
- http://drupal.org/project/drupalpro