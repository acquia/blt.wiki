BLT 9 is currently incompatible with some features of ACSF, due primarily to the fact that BLT 9 only supports Drush 9 and Drupal 8.5+, whereas ACSF only supports Drush 8 and Drupal 8.3. This page outlines the current status of compatibility, known issues, and workarounds.

Note that this page is a community-supported effort. The workarounds listed here are not officially supported by Acquia.

## Out-of-the-box experience
Currently, you cannot deploy BLT 9-based projects to ACSF without some modifications. Attempting to deploy BLT 9 projects will result in failed deploys due to errors such as "Command acsf-init-verify is not defined": https://github.com/acquia/blt/issues/2708

This is due to the fact that ACSF attempts to invoke Drush commands provided by its own Drupal module (such as acsf-init-verify). This module is only compatible with Drush 8. When ACSF attempts to run these commands, Drush redispatches to the project version of Drush (Drush 9), which cannot find the commands. This redispatching cannot be easily prevented: https://github.com/drush-ops/drush/issues/3500

## Workaround
Currently, you can work around these compatibility issues by making some changes to your project and ACSF environment. However, this still results in a substandard experience. Specifically, no one has currently developed a workaround to allow configuration imports and database updates to happen automatically on code deploys and updates. Such a workaround should be possible, but hasn't yet been documented. See also https://github.com/acquia/blt/issues/2725

The detailed steps to deploy code to ACSF with BLT 9 are described here.

### Remove Drush binary from the build artifact
If the Drush 9 binary is present in your build artifact, ACSF's global version of Drush will redispatch to the local version and cause errors. The only way to prevent this is to remove the local version of Drush in the traditional Composer vendor directory.

This can be done using BLT's command hooks. Add the following lines to `blt/blt.yml`:

```yml
command-hooks:
  post-deploy-build:
    dir: '/tmp/artifact'
    command: 'rm -rf vendor/drush && rm -f vendor/bin/drush && composer dump-autoload'
```

Note that the build directory in this example is hardcoded to support Acquia Pipelines. If you are building deploy artifacts in another environment, you'll likely need to change this path. See https://github.com/acquia/blt/issues/2722

### Adding back Drush 9 using composer-bin-plugin

Now that you've removed the local Drush 9 library, ACSF Drush will stop redispatching and causing errors about missing commands. However, you still need _some_ local version of Drush 9 in order to run BLT commands, which only work with Drush 9.

The solution to this is to use Composer Bin Plugin to isolate these dependencies: https://github.com/bamarni/composer-bin-plugin

Start by adding it to your composer dependencies: `composer require bamarni/composer-bin-plugin`

Now edit composer.json and add the following:

```json
"extra": {
  "bamarni-bin": {
    "bin-links": false
  },
}
```

```json
"scripts": {
  "post-install-cmd": ["@composer bin all install --ansi"]
}
```

Now create a `vendor-bin` directory in your repo root. Within this, create `drush-8` and `drush-9` directories.

In `drush-8`, add a `composer.json` file with the following contents:
```json
{
    "require": {
        "drush/drush": "8.1.16"
    }
}
```

In `drush-9`, add a `composer.json` file with the following contents:
```json
{
    "require": {
        "drush/drush": "^9.2",
        "theofidry/composer-inheritance-plugin": "^1.0"
    }
}
```

Finally, commit all of this to your repo.

### Configure ACSF to call Drush correctly
Now that you have the separate versions of Drush 8 and 9 in your codebase, you have to configure ACSF to call them. This can be done by modifying ACSF's bash profile. This is easiest to do with a script. Add this script to your codebase and run it on each of your ACSF servers: https://pastebin.com/DpqBgZnZ

### Remove Cloud Hooks
If you've added any Cloud hooks such as post-code-deploy or post-code-update, be sure to remove these. They will cause deploys and site stagings to fail. See https://github.com/acquia/blt/issues/2723

## Next steps
We are currently trying to implement a workaround that would at least allow config imports / db updates to run whenever you deploy code via the ACSF UI. This would be done by hooking into the db-update factory hook. If this works, it should be fairly straightforward to extend this to running a post-code-update hook as well.