## This wiki page is deprecated

It will be removed in the near future. Please add additional issues to the FAQ file in the standard BLT documentation.

## Original content

BLT provides automation commands that wrap other tools. This can greatly speed and simplify development.

However, there is a cost to automation. Debugging is more complex when the underlying issue is obscured by a layer of automation. 

If one of the underlying tools encounters an issue, BLT will fail. Most BLT issues are actually caused a bug or misconfiguration in a lower level tool, like Drupal VM, Composer, or Drush. 

To diagnose and debug BLT issues effectively, follow the general troubleshooting steps below.

## General troubleshooting steps

1. Run `blt doctor` and read the output. It may diagnose the issue for you.
1. If you're encountering an issue with a BLT command, add the `-verbose` flag. The output may be more enlightening.
   If BLT encounters an error when running a command, like a drush command, try running that command directly without BLT. For instance, running `blt local:setup -verbose` may output:

        ...
        [drush] Changing working directory to: /Users/me/Sites/mysite/docroot
        [drush] Executing: /Users/me/Sites/mysite/vendor/bin/drush @blted8.local --site-name="BLTed 8" --site-mail="no-reply@acquia.com" --account-name="admin" --account-pass="admin" --account-mail="no-reply@acquia.com" --uri=default --yes --verbose site-install "lightning" "install_configure_form.update_status_module='array(FALSE,FALSE)'"
        Loaded alias @blted8.local from file
        ...

   In this case, BLT is simply executing the following drush command for you:

        /Users/me/Sites/mysite/vendor/bin/drush @blted8.local --site-name="BLTed 8" --site-mail="no-reply@acquia.com" --account-name="admin" --account-pass="admin" --account-mail="no-reply@acquia.com" --uri=default --yes --verbose site-install "lightning" "install_configure_form.update_status_module='array(FALSE,FALSE)'"

   To debug the problem, just run the drush command directly on the command line. It may be easier to navigate without BLT. Once the problem is resolved, go back to using BLT's automation layer.

1. Read the common errors below to see if a solution for your issue already exists.
1. Submit an issue in the issue queue.


## Common errors

Below is a list of commonly encountered errors, using the following format:

***

__Scenario__: [scenario]

__Symptom__: [symptom]

Possible issues:
  - __Cause__: [cause]. __Solution__: [solution]
  - __Cause__: [cause]. __Solution__: [solution]


***

__Scenario__: Executing `blt local:setup` when using Drupal VM.

__Symptom__: `write: Broken pipe` in output.

This is typically caused by drush failing to persistently SSH into the remote machine using a drush alias.

__Possible issues__:
  - __Cause__: Multiple VMs are running on the same IP. __Solution__: shut down other VMs.

***

__Scenario__: Executing `composer update`.

__Symptom__: An error like this is output:

    The requested package drupal/[something] *@stable is satisfiable by drupal/[something][...] but these conflict with your requirements or minimum-stability.

Possible issues:
  - __Cause__: Your minimum-stability in composer.json is too high. __Solution__: Lower the minimum-stability in composer.json.
  - __Cause__: No stable package exists for the listed package. __Solution__: Change the version constraint for the package in composer.json.

***

__Scenario__: Executing `composer update`.

__Symptom__: `Class PhantomInstaller\Installer is not autoloadable, can not call post-update-cmd script`

Possible issues:
  - __Cause__: You do not have PhantomJS installed, but you're calling a PhantomJS method in a post-update-cmd script. __Solution 1__: Remove the post-update-cmd script from composer.json. __Solution 2__: Require jakoch/phantomjs-installer in your composer.json.

***

__Scenario__: Executing `blt vm` or `vagrant up`

__Symptom__: Error containing `ERROR! no action detected in task. This often indicates a misspelled module name, or incorrect module path.`

Possible issues:
  - __Cause__: Ansible is out of date. __Solution__: Update Ansible

