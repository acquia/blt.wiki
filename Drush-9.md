Drush 9 brings many breaking changes to common workflows. BLT version 9.0.x and above aim to be fully compatible with Drush 9. However, some manual updates to your codebase may be required.

## Aliases
Drush 9 uses a new format for site alias files. You will need to convert your existing `.aliases.drushrc.php` files to the new `.aliases.yml` format.

If you are using BLT's suggested convention of storing aliases in `drush/site-aliases`, then the process of converting to the new format is as simple as running `drush site:alias-convert`.\

## Installing site from existing configuration

Almost all BLT builds import configuration during site install. To make this continue working with Drush 9, you must make the following modifications to your application.

Add [core patch](https://www.drupal.org/files/issues/2788777-91.patch) to [support configuration import from profiles](khttp://drupal.org/node/2788777) (this is manual, there is no command):

        "patches": {
            "drupal/core": {
                "Allow a profile to be installed from existing config": "https://www.drupal.org/files/issues/2788777-91.patch"
            }
         }

Add the following key to your custom profile's [profile-name].info.yml file, indicating that configuration should be imported during profile installation:

    config_install: true

Add the following key to `blt/project.yml`, indicating that the `--config-dir` option should not be used during `drush site-install`.

    setup:
      drupal:
        install:
          import-config: false

Finally, it's recommended to remove any explicit dependencies, default configuration, or install hooks from your custom install profile in order to prevent conflicts with site configuration stored in `config/default`.

If you are using features, part of features is incompatible with Drush 9. Update project.yml to work around:

    cm.features.no-overrides: false