Since [WP Engine](http://daftlabs.com/wpengine) is overwhelmingly our go-to host for WordPress hosting, our development environment should reflect this multi-tenant approach.

In our new WordPress workflow:

1. Each "site" is simply a repo containing the `wp-content/*` folders
2. [VVV](https://github.com/varying-vagrant-vagrants/vvv/) is used for local development environments
3. [VV](https://github.com/bradp/vv) can optionally be used to simplify the process of setting up new sites in your VVV config.

Codeship is used for deployment. See: [https://github.com/joshleecreates/wpengine-deploy-script](https://github.com/joshleecreates/wpengine-deploy-script)