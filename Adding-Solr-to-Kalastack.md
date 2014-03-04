Currently, Kalastack does not come with Apache Solr installed by default, as it would add significantly extra to download even for those who don't use it. If you want to utilize Solr on your box, navigate to your Kalastack directory in the command prompt and follow these steps:

###Installing Apache Solr
Halt the box if its running:
```bash
$ vagrant halt
```
Set the KALABOX_SOLR environmental variable on the command line and run vagrant up
```bash
$ export KALABOX_SOLR=TRUE
$ vagrant up --provision
$ unset KALABOX_SOLR
```

##Testing Solr
To ssh into your server, from within ~/kalastack, issue:
```bash
$ vagrant ssh
```

You should now be able to hit the solr admin page at http://solr.kala:8983/solr/admin/ if your /etc/hosts file is set up to point 1.3.3.7 to solr.kala.
To get up and running on Pantheon integration, visit the github documentation.

##Pointing Drupal to your local solr search environment
Kalabox provides us with a local solr instance. This is awesome. You'll initially need to set up your site to connect to this instance instead of Pantheon's.
To use our local configuration, you will most likely need to disable the connection to Patheon's solr instance for each solr-enabled site, though kalastack 2.x should turn this off for you when you pull the DB down.
```bash
$ drush -y dis pantheon_apachesolr
```

Now, we must set the server to use our localhost and enable it at /admin/config/search/search_api/. 

On first run you should clear out the contents of the search index by first clicking on its name, then the "Clear all indexed data" button.

We find the index ID of the solr index (4 here, but the number may differ for you)
```bash
$ drush search-api-status
   Id  Index              % Complete  Indexed  Total
   4   my custom index    0%          0        1597
```
now we re-index the site, specifying the solr index ID (4), and the number of items to index (2000). We can also increase the batch size up from its default (10) to a more impressive count (200):
```bash
$ drush search-api-index 4 2000 200
```

and verify our index status for completeness
```bash
$ drush search-api-status
   Id  Index              % Complete  Indexed  Total
   4   my custom index    100%         1597     1597
```

Tomcat's implementation and the solr schema can be differ between environments.
Whenever you pull a new database from upstream from Pantheon, you should repeat deleting the index, then re-indexing your site if your views leverage solr, or if you rely on search for the task at hand. 