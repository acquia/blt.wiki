BLT 9 is currently incompatible with some features of ACSF, due primarily to the fact that BLT 9 only supports Drush 9 and Drupal 8.5+, whereas ACSF only supports Drush 8 and Drupal 8.3. This page outlines the current status of compatibility, known issues, and workarounds.

## Out-of-the-box experience
Currently, you cannot deploy BLT 9-based projects to ACSF. Attempting to deploy BLT 9 projects will result in failed deploys due to errors such as "Command acsf-init-verify is not defined": https://github.com/acquia/blt/issues/2708

This is due to the fact that ACSF attempts to invoke Drush commands provided by its own Drupal module (such as acsf-init-verify). This module is only compatible with Drush 8. When ACSF attempts to run these commands, Drush redispatches to the project version of Drush (Drush 9), which cannot find the commands. This redispatching cannot be easily prevented: https://github.com/drush-ops/drush/issues/3500

## Workaround
Currently, you can work around these compatibility issues by making some changes to your project and ACSF environment. However, this still results in a substandard experience. Specifically, no one has currently developed a workaround to allow configuration imports and database updates to happen automatically on code deploys and updates. Such a workaround should be possible, but hasn't yet been documented. See also https://github.com/acquia/blt/issues/2725

The detailed steps to deploy code to ACSF with BLT 9 are described here.

### Remove Drush binary from the build artifact
If the Drush 9 binary is present in your build artifact (WIP, saving draft...)