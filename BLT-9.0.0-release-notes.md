To upgrade, use Composer to update BLT: 

```
composer self-update
rm -rf vendor
composer require acquia/blt:^9.0.0 --no-update && composer update acquia/blt --with-all-dependencies
```

Read the [Upgrading from Drush 8 to Drush 9](https://github.com/acquia/blt/wiki/Upgrading-from-Drush-8-to-Drush-9) instructions, particularly if you are not using a recent version of Lightning.

The following significant changes have been made in BLT 9.x and should be manually reviewed.

## Audit and renaming of all BLT commands

Based on a [good deal of conversation](https://github.com/acquia/blt/issues/2452) and [public survey](https://docs.google.com/forms/d/e/1FAIpQLSevUditb23M6NGIwfy-fQcXnguhuqiFBeWMIZ_858rJGkjtAg/viewanalytics), we've reorganized BLT's command names to be more consistent and comprehensible.

Backwards compatibility has been preserved, you can still use the old command names if you'd prefer.

```
Available commands:
  doctor                               Inspects your local blt configuration for possible issues.
  help                                 Displays help for a command
  list                                 Lists commands
  setup                                Executes source:build:* and installs Drupal via setup.strategy.
  status                               Gets BLT status.
  tests                                [ta|test|tests:all] Runs all tests, including Behat, PHPUnit, and security updates check.
  wizard                               Wizard for setting initial configuration.
 artifact
  artifact:ac-hooks:post-code-deploy   Execute updates against an artifact hosted in AC Cloud.
  artifact:ac-hooks:post-code-update   Execute updates against an artifact hosted in AC Cloud.
  artifact:build                       [ab|deploy:build] Builds deployment artifact.
  artifact:build:simplesamlphp-config  [absc] Copies custom config files to SimpleSamlPHP in deploy artifact.
  artifact:deploy                      [ad|deploy] Builds separate artifact and pushes to git.remotes defined blt.yml.
  artifact:install:drupal              [aid|deploy:drupal:install] Installs Drupal, imports config, and executes updates.
  artifact:sync:all-sites              [asas] Syncs database and files and runs updates.
  artifact:update:drupal               [aud|deploy:update] Update the database to reflect the state of the Drupal file system.
  artifact:update:drupal:all-sites     [auda] Update the database to reflect the state of the Drupal file system.
 blt
  blt:config:dump                      [bcd|dump|config:dump] Dumps all configuration values.
  blt:config:get                       [bcg|config:get] Gets the value of a config variable.
  blt:init:git-hooks                   [big|setup:git-hooks] Installs BLT git hooks to local .git/hooks directory.
  blt:init:settings                    [bis|settings|setup:settings] Generates default settings files for Drupal and drush.
  blt:init:shell-alias                 [alias|install-alias] Installs the BLT alias for command line usage.
  blt:source:cleanup                   [bsc|cleanup] Removes deprecated BLT files and directories.
  blt:update                           [bu|update] Updates files from BLT's template and executes scripted updates.
 drupal
  drupal:config:import                 [dci|setup:config-import] Imports configuration from the config directory according to cm.strategy.
  drupal:hash-salt:init                [dhsi|setup:hash-salt] Writes a hash salt to ${repo.root}/salt.txt if one does not exist.
  drupal:install                       [di|setup:drupal:install] Installs Drupal and sets correct file/directory permissions.
  drupal:sql:import                    [dsi] Imports a .sql file into the Drupal database.
  drupal:sync:all-sites                [dsa|sync:all] Synchronize each multisite.
  drupal:sync:db:all-sites             [dsba|sync:all:db] Iteratively copies remote db to local db for each multisite.
  drupal:sync:default:db               [dsb|drupal:sync:db|sync:db] Copies remote db to local db for default site.
  drupal:sync:default:site             [ds|drupal:sync:default|sync|sync:refresh] Synchronize local env from remote (remote --> local).
  drupal:sync:files                    [dsf|sync:files] Copies remote files to local machine.
  drupal:toggle:modules                [dtm|toggle|setup:toggle-modules] Enables and uninstalls specified modules.
  drupal:update                        [du|setup:update] Update current database to reflect the state of the Drupal file system.
 recipes
  recipes:acsf:init:all                [acsf|acsf:init] Initializes ACSF support for project.
  recipes:acsf:init:drush              [raid|acsf:init:drush] Refreshes the ACSF settings and hook files.
  recipes:acsf:init:hooks              [raih] Creates "factory-hooks/" directory in project's repo root.
  recipes:aliases:init:acquia          [raia|aliases] Generates new Acquia site aliases for Drush.
  recipes:blt:init:command             [rbic|examples:init] Generates example files for writing custom commands and hooks.
  recipes:ci:gitlab:init               [rcgi|ci:gitlab:init] Initializes default GitLab Pipelines configuration for this project.
  recipes:ci:pipelines:init            [rcpi|ci:pipelines:init] Initializes default Acquia Pipelines configuration for this project.
  recipes:ci:probo:init                [rcpri|ci:probo:init] Initializes default Probo CI configuration for this project.
  recipes:ci:travis:init               [rcti|ci:travis:init] Initializes default Travis CI configuration for this project.
  recipes:cloud-hooks:init             [rchi|setup:cloud-hooks] Installs Acquia cloud hooks.
  recipes:config:init:splits           [rcis|splits] Generates empty config_split splits for the selected environments.
  recipes:drupalvm:destroy             [rdd|vm:nuke] Destroys existing VM and all related configuration.
  recipes:drupalvm:init                [rdi|vm] Configures and boots a Drupal VM.
  recipes:multisite:init               [rmi|multisite] Generates a new multisite.
  recipes:simplesamlphp:init           [rsi|saml|simplesamlphp:init] Initializes SimpleSAMLphp for project.
 source
  source:build                         [sb|setup:build] Generates all required files for a full build.
  source:build:composer                [sbc|setup:composer:install] Installs Composer dependencies.
  source:build:frontend                [sbf|frontend] Runs all frontend targets.
  source:build:frontend-assets         [sbfa|frontend:build] Executes source:build:frontend-assets target hook.
  source:build:frontend-reqs           [sbfr|frontend:setup] Executes source:build:frontend-reqs target hook.
  source:build:simplesamlphp-config    [sbsc] Copies customized config files into vendored SimpleSamlPHP.
  source:fix:php-standards             [sfps|fix|phpcbf|fix:phpcbf] Fixes and beautifies custom code according to Drupal Coding standards.
 tests
  tests:behat:init:config              [tbic|setup:behat] Generates tests/behat/local.yml file for executing Behat tests locally.
  tests:behat:init:phantomjs           [tbip] Ensures that the PhantomJS binary is present.
  tests:behat:list:definitions         [tbd|tests:behat:definitions] Lists available Behat step definitions.
  tests:behat:run                      [tbr|behat|tests:behat] Executes all behat tests. This optionally launch PhantomJS or Selenium prior to execution.
  tests:composer:validate              [tcv|validate:composer] Validates root composer.json and composer.lock files.
  tests:frontend:run                   [tfr|tests:frontend|frontend:test] Executes frontend-test target hook.
  tests:php:lint                       [tpl|lint|validate:lint] Runs a PHP Lint against all validate.lint.filesets files.
  tests:php:sniff:deprecated           [tpsd|deprecated] Detects usage of deprecated custom code.
  tests:phpcs:sniff:all                [tpsa|phpcs|tests:phpcs:sniff|validate:phpcs] Executes PHP Code Sniffer against all phpcs.filesets files.
  tests:phpcs:sniff:files              [tpsf] Executes PHP Code Sniffer against a list of files, if in phpcs.filesets.
  tests:phpunit:run                    [tpr|phpunit|tests:phpunit] Executes all PHPUnit tests.
  tests:security:check:updates         [tscu|security|tests:security-updates] Check local Drupal installation for security updates.
  tests:server:kill                    [tsk] Kills running PHP web server.
  tests:server:start                   [tss] Starts a temporary PHP web server.
  tests:twig:lint:all                  [ttla|twig|tests:twig:lint|validate:twig] Executes Twig validator against all validate.twig.filesets files.
  tests:twig:lint:files                [ttlf] Executes Twig validator against a list of files, if in twig.filesets.
  tests:yaml:lint:all                  [tyla|yaml|tests:yaml:lint|validate:yaml] Executes YAML validator against all validate.yaml.filesets files.
  tests:yaml:lint:files                [tylf] Executes YAML validator against files, if in validate.yaml.filesets.
```

## PHP

BLT 9 requires a minimum version of PHP 7.0.

## Drush

BLT 9 requires Drush 9. If you are upgrading from BLT 8.9.x (which required Drush 8), BLT will automatically update the package-local version of Drush. 

BLT will update your drush aliases in `drush/site-aliases` to Drush 9 compatible aliases. This is done via the `drush site:alias-convert` command. Please verify that Drush has converted your aliases correctly. It may be necessary to tweak the aliases manually.

You may also use the new `blt recipes:aliases:init:acquia` command to automatically generate Drush 9 aliases for your Acquia Cloud application.

However, this may require changes to your workflow and third-party integrations. See [advice on using Drush 9](https://github.com/acquia/blt/wiki/Drush-9).

## Wizard

After creating a new project, or simply running the new `blt wizard` command, BLT will provide you with a series of prompts to help configure your new project. You can also provide your answers to the prompts non-interactively by passing a recipe yml file: `blt wizard --recipe=my-recipe.yml`.

![](https://github.com/acquia-pso/blt-blog/raw/master/images/blt-wizard.gif)

## DrupalVM

* All BLT commands must now be run inside the VM. BLT will no longer proxy `blt` commands into the VM using Drush aliases or `vagrant ssh`.
* BLT now supports generating a DrupalVM instance using either the default `geerlingguy/ubuntu1604` base box or the somewhat newer and faster `beet/box`. 
* BLT now provisions Drupal VM with PHP 7.1 and Node 9 by default.

Re-create your VM to take advantage of these features: 
```
blt recipes:drupalvm:destroy && blt recipes:drupalvm:init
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

## Multisite & Site Factory (ACSF)

### Site-specific BLT config

You may now define site-specific BLT configuration in a `docroot/sites/[site]/blt.yml` file. You may also define site-specific drush configuration in `docroot/sites/[site]/drush.yml`, and local-only per-site drush configuration in `docroot/sites/[site]/local.drush.yml`. 

### Site-specific Config Splits

You may now define site-specific Drupal configuration via a [multisite configuration split](http://blt.readthedocs.io/en/9.x/readme/config-split/#multisite-split). Site specific config should be stored in `config/sites/[site]`.

### ACSF

All default ACSF hooks have been updated in accordance with new best practices. 

### recipes:multisite:init

A new `blt recipes:multisite:init` will create a new `docroot/sites/[site]` dir containing all suggested config files. It will also create a new drush alias in `drush/sites/[site].site.yml` and a new config directory for per-site config at `config/sites/[site]`.

![](https://github.com/acquia-pso/blt-blog/raw/master/images/multisite-generate.gif)

### Drupal VM integration

If you use the new `blt recipes:multisite:init` command to create a multisite, your Drupal VM configuration will be automatically updated with a new virtual host entry for that multisite.

## BLT Environment config

BLT now supports environment-specific config. `blt [command] --environment=[env-name]` will cause BLT to load config  from `blt/[env-name].blt.yml`. Alternatively, you may define BLT_ENV variable in your shell.

This is done by default on Travis CI and Acquia Pipelines, which load `blt/ci.blt.yml.`

If you use Config Split, BLT will also automatically activate the corresponding environmental Config Split. This behavior is identical to BLT 8.9.x, but the recommended location of environment splits has changed to `config/envs`.

## File overrides

Some project-specific files have been updated and will be automatically updated to the stock BLT version. If you have updated these files, you may have to merge your changes with those provided by BLT:
- .gitignore