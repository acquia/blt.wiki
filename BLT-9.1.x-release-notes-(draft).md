BLT 9.1.x does not yet have a stable release. However, this page captures all of the significant user-facing changes to date and any necessary upgrade steps.

To upgrade, [use Composer to update BLT](http://blt.readthedocs.io/en/latest/readme/updating-blt/), as usual: composer require acquia/blt:^9.1.0 --no-update && composer update

The following significant changes have been made in BLT 9.1.x and should be manually reviewed.

## DrupalVM
BLT now supports generating a DrupalVM instance using either the default geerlingguy/ubuntu1604 base box or the somewhat newer and faster beet/box. It also provisions PHP 7.1 and Node 9 by default.

Consider recreating your VM to take advantage of these features: `blt vm:nuke && blt vm`

## Acquia Pipelines
BLT now configures Pipelines to use PHP 7.1 by default, and also works with CDEs out of the box. Consider recreating your acquia-pipelines.yml file to take advantage of these features: `blt ci:pipelines:init`

## Drush versions
BLT 9.1.x requires Drush 9. If you are upgrading from BLT 8.9.x (which required Drush 8), BLT will automatically update the package-local version of Drush. However, this may require changes to your workflow and third-party integrations.

This page contains advice on using Drush 9: https://github.com/acquia/blt/wiki/Drush-9