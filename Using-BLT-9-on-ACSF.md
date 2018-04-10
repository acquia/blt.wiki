This page outlines how to deploy projects based on BLT 9 to ACSF. Note that this page is a community-supported effort. The methods listed here are not officially supported by Acquia.

## Motivation
Because BLT 9 requires Drush 9, some additional configuration is necessary for it to run on ACSF. See https://docs.acquia.com/site-factory/known-issues

Attempting to deploy BLT 9 projects without the changes listed below will result in failed deploys due to errors such as "Command acsf-init-verify is not defined" (see https://github.com/acquia/blt/issues/2708

This is due to the fact that ACSF attempts to invoke Drush commands provided by its own Drupal module (such as acsf-init-verify), which are only compatible with Drush 8. Drush redispatches these calls to the project version of Drush (Drush 9), which cannot find the commands. This redispatching cannot be easily prevented (see https://github.com/drush-ops/drush/issues/3500) except by completely removing the project version of Drush as described below.

The general solution covered here is to remove the local project version of Drush to prevent the redispatching, then add isolated versions of Drush 8/9 to your project using Composer Bin Plugin, and finally configure ACSF to use the new isolated project-local Drush versions.

Note that this method still does not allow configuration imports and database updates to happen automatically on code deploys and updates. Such a workaround should be possible, but hasn't yet been documented. See also https://github.com/acquia/blt/issues/2725

## Deploying to ACSF
Take the following steps to deploy to ACSF with BLT 9.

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

### Add back Drush 9 using composer-bin-plugin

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

## Troubleshooting

The above steps should be sufficient to deploy code to ACSF. If you are still having trouble, consider the following tips.

### Errors the first time you deploy

If you followed all of the tips above and get errors when you deploy the new code for the first time, and the code currently deployed to ACSF has a project-local version of Drush 9, it's possible that ACSF is still calling your project's version of Drush _prior_ to deploying the new code, which causes the deployment to fail. You will need to remove the existing version of Drush from the codebase on the server prior to deploying your new code.

### Configure ACSF to call Drush correctly
ACSF normally calls global versions of Drush that are pre-installed on the servers. These can redispatch to local versions as necessary.

In some situations, you may want to force ACSF to directly call your project-local versions of Drush. This can be done by modifying ACSF's bash profile. This is easiest to do by running a script such as this on each of your servers: https://pastebin.com/DpqBgZnZ

### Remove Cloud Hooks
If you've added any Cloud hooks such as post-code-deploy or post-code-update, be sure to remove these. They will cause deploys and site stagings to fail. See https://github.com/acquia/blt/issues/2723