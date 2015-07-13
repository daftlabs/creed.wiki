# WordPress Workflow

## Set up

1. As a general guide, we follow [this workflow](https://github.com/daftlabs/creed/wiki/Github-Workflow)
2. Once you have succesffully launched vagrant, you can set up a custom local domain, like "wordpress.dev",
by editing your computer's hosts file (at `/etc/hosts` on a mac). Add a single line with your vagrant machine's 
IP address, a space, and "wordpress.dev" E.g.: `33.33.33.8 wordpress.dev`
3. Connect to the site in your browser. Complete the WordPress installation. What you enter at this step does not matter.
4. Activate the plugin WP Migrate DB Pro and pull from a staging or production site.*

* NB: Most sites are not yet set up with WP Migrate DB Pro. In this case, the free version, WP Migrate DB can be used:

1. Log in to the production website's wp-admin area.
2. If the plugin WP Migrate DB is not installed, install and activate it. This is one of the *only* times installing a plugin directly on a production site is OK.
3. Download a database dump using WP Migrate DB. If you used "wordpress.dev" above, your replacement string will be `//wordpress.dev` — the path replacement string is unimportant.
4. To connect to your local DB, ensure you have `vagrant up`'ed, then use Sequel Pro with the following connection settings:

DB Host: `127.0.0.1`
User: `root` (or `wordpress`)
Password: `insecure`
SSH Host: (the IP for your vagrant instance)
SSH User: `vagrant`
SSH Pass: `vagrant` (Or you may need to use your vagrant private key, depending on your version of Vagrant)

5. Import the db dump into your local database. 

__**Never do this process in reverse — do not overwrite production WordPress databases!**__
