BLT 9.1.x does not yet have a stable release. However, this page captures all of the significant user-facing changes to date and any necessary upgrade steps.

To upgrade, use Composer to update BLT: 

```
composer self-update
composer require acquia/blt:^9.0.0 --no-update && composer update acquia/blt --with-all-dependencies
```

The following significant changes have been made in BLT 9.1.x and should be manually reviewed.

## Drush

BLT 9 requires Drush 9. If you are upgrading from BLT 8.9.x (which required Drush 8), BLT will automatically update the package-local version of Drush. 

BLT will update your drush aliases in `drush/site-aliases` to Drush 9 compatible aliases. You may also use the new `blt generate:aliases:acquia` command to automatically generate Drush 9 aliases for your Acquia Cloud application.


However, this may require changes to your workflow and third-party integrations. See [advice on using Drush 9](https://github.com/acquia/blt/wiki/Drush-9).

## DrupalVM

BLT now supports generating a DrupalVM instance using either the default `geerlingguy/ubuntu1604` base box or the somewhat newer and faster `beet/box`. It also provisions PHP 7.1 and Node 9 by default.

Consider recreating your VM to take advantage of these features: 
```
blt vm:nuke && blt vm
```

## Acquia Pipelines

BLT now configures Pipelines to use PHP 7.1 by default, and also works with CDEs out of the box. Files and databases are automatically synced to CDEs upon creation. 

You may now also define ci-only BLT configuration in `blt/ci.blt.yml`.

Consider recreating your acquia-pipelines.yml file to take advantage of these features: 
```
blt ci:pipelines:init
```

## Drupal Settings Includes

BLT now includes [default memcache configuration for Acquia Cloud](https://github.com/acquia/blt/blob/9.1.x/settings/memcache.settings.php). 

## Multisite support

### Site-specific config

You may now define site-specific BLT configuration in a `docroot/sites/[site]/blt.yml` file. You may also define site-specific drush configuration in `docroot/sites/[site]/drush.yml`, and local-only per-site drush configuration in `docroot/sites/[site]/local.drush.yml`. 

### recipes:multisite:init

A new `blt recipes:multisite:init` will create a new `docroot/sites/[site]` dir containing all suggested config files. It will also create a new drush alias in `drush/sites/[site].site.yml` and a new config directory for per-site config at `config/sites/[site]`.

### Config Splits

BLT now supports a [multisite configuration split](http://blt.readthedocs.io/en/9.x/readme/config-split/#multisite-split). Site specific config should be stored in `config/sites/[site]`.

### ACSF

All default ACSF hooks have been updated in accordance with new best practices. 

## BLT Environment config

BLT now supports environment-specific config. `blt [command] --environment=[env-name]` will cause BLT to load config  from `blt/[env-name].blt.yml`. Alternatively, you may define BLT_ENV variable in your shell.

This is done by default on Travis CI and Acquia Pipelines, which load `blt/ci.blt.yml.`

