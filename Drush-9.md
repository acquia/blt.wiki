Drush 9 brings many breaking changes to common workflows. BLT version 9.0.x and above aim to be fully compatible with Drush 9. However, some manual updates to your codebase may be required.

## Aliases
Drush 9 uses a new format for site alias files. You will need to convert your existing `.aliases.drushrc.php` files to the new `.aliases.yml` format.

If you are using BLT's suggested convention of storing aliases in `drush/site-aliases`, then the process of converting to the new format is as simple as running `drush site:alias-convert`.