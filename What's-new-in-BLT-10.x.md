BLT 10.x brings a few major architectural changes from 9.2.x, as well as a large number of smaller enhancements. This page lists a few of the biggest changes, but is by no means comprehensive (there have been several hundred commits to fix bugs or add new functionality in 10.x). For a comprehensive list, see the CHANGELOG.

## composer-merge-plugin has been removed

BLT 9.2.x used wikimedia/composer-merge-plugin to help manage BLT dependencies alongside downstream project dependencies. While this was convenient from a dependency management perspective, in practice it caused a lot of issues when Composer files would get out of sync or go missing, or when downstream projects wanted to override dependency versions.

BLT 10.x takes a simpler approach by moving any dependencies of downstream BLT projects into the template composer.json file for those projects, and retaining any direct dependencies of BLT in BLT's own composer.json. This is more intuitive for end users, less error prone, and gives BLT users more control over what dependencies are included.

## Newer supported versions of several packages

BLT now supports Drush 9.6, DrupalVM 5, Drupal 8.7, and defaults to PHP 7.2.

## BLT plugins

BLT 9.2.x allowed projects to define custom commands and override existing commands, but only within the scope of the current project.

BLT 10.x now allows users to package these commands as plugins and distribute them as Composer packages. These can be used to provide new functionality or override existing functionality. The long-term goal is to have a broader array of community-supported BLT features (such as specific CI system integrations) as plugins, while Acquia maintains the core BLT product.

## Improved multisite, ACSF, and testing support

Although many multisite and ACSF enhancements have been backported to 9.2.x as well, a few BC-breaking changes will only exist in 10.x. These may be especially useful for projects doing multisite automated testing.

## Drupal tests

You can now run Drupal tests as part of BLT's test suite out of the box.

## ORCA integration (tentative)

We hope to integrate with https://github.com/acquia/orca

## Improve settings management

The location and contents of settings files have been revamped to allow for easier and more consistent organization, especially on multisite setups and on Acquia hosting.