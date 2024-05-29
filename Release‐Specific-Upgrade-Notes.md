The majority of the time, there are no "specific" changes to watch out for when you update POSM or POSM-PW, but sometimes there are!

## Upgrading POSM to v4.4.0

2022 brought us Zen Cart v1.5.8 and _POSM_ v4.4.0 provides that integration.  If you've purchased an earlier version of _POSM_, this document identifies the changes you might need to make in your update to v4.4.0.  The major changes in this version are:

1. [Notification Changes](./posm_notifications.md).  *POSM's* notifications have been modified to use a `NOTIFY_` prefix &mdash; otherwise, any observers that use the [snake_cased event-name syntax](https://docs.zen-cart.com/dev/code/notifiers/#snake_cased-event-name) will  fail to get that message in zc158!  The *legacy* notifications are still present in *POSM* v4.4.0 to support any back-testing needed to your custom observers as you convert them to use the now-current forms of notification. ***Note***: All *legacy* notifications **will be removed** in *POSM* v5.0.0!
2. *POSM*'s admin tools now use the Bootstrap framework introduced in the Zen Cart 1.5.6 admin.
3. Updates to support inter-operation with PHP 8.2.

## Upgrading POSM to v5.0.0 (and later)

POSM v5.0.0 (and later) is distributed as a Zen Cart _encapsulated plugin_.  While this change will make plugin upgrades much easier going forward, the initial upgrade from a POSM version _prior to_ v5.0.0 requires
1. Removal of a non-encapsulated version's files from your site.
2. A couple of _**core-file changes**_ if your site is running on Zen Cart v1.5.8a, 2.0.0 or 2.0.1.

_**Note**_: _This upgrade makes no changes_ to either your POSM configuration settings or option-combinations created.

### Removing Non-Encapsulated Version's Files
These files must be removed prior to installing an _encapsulated_ version, else you will _likely_ experience PHP errors and other unwanted behavior when running your site's admin.

1. Copy the plugin's `/YOUR_ADMIN/posm_500_update_file_checks.php` to the root of your Zen Cart's admin directory, where the file `admin_access.php` resides.
2. Navigate to your Zen Cart admin's home page (e.g. `https://mysite.com/myadmin`), add a parameter to that URL (`https://mysite.com/myadmin?cmd=posm_500_update_file_checks`) and press the &quot;Enter&quot; key to cause the script to run.
   - If no non-encapsulated _POSM_ files are found, you'll be returned to your admin's home page with a _successful_ message.
   - Otherwise, follow the instructions from the tool to cause those non-encapsulated files to be removed or renamed so that the _encapsulated_ version can be installed without issue.
3. When all files have been successfully removed or renamed, delete the file you copied in step#1.

### Core-File Changes
If your site runs on Zen Cart 1.5.8a, 2.0.0 or 2.0.1, there are some core-file changes required for the _encapsulated_ versions of POSM to operate correctly on your storefront.

#### `/ajax.php`
This file, updated in releases _following_ Zen Cart 2.0.0 via [this PR](https://github.com/zencart/zencart/pull/6462) enables an _encapsulated_ plugin to provide additional AJAX handlers. An additional [PR](https://github.com/zencart/zencart/pull/6462) corrects a potential PHP error. If your site runs on Zen Cart 1.5.8a, 2.0.0 or 2.0.1, you can safely replace the file with its [updated version](https://raw.githubusercontent.com/zencart/zencart/master/ajax.php).

#### `/includes/classes/initSystem.php`
This file, updated in the release _following_ Zen Cart 2.0.1 via [this PR](https://github.com/zencart/zencart/pull/6480) corrects the storefront auto-load of an _encapsulated_ plugin's class files.  If your site runs on Zen Cart 1.5.8a, 2.0.0 or 2.0.1, you can safely replace the file with its [changed version](https://raw.githubusercontent.com/zencart/zencart/master/includes/classes/InitSystem.php).

#### `/includes/classes/ResourceLoaders/CatalogArraysLanguageLoader.php`
This file, updated in the release _following_ Zen Cart 2.0.1 via [this PR](https://github.com/zencart/zencart/pull/6493) enables storefront overrides of an _encapsulated_ plugin's `extra_definitions` language files.  If your site runs on Zen Cart 1.5.8a, 2.0.0 or 2.0.1, you can safely replace the file with its [changed version](https://raw.githubusercontent.com/zencart/zencart/master/includes/classes/ResourceLoaders/CatalogArraysLanguageLoader.php).

#### `/includes/classes/PluginSupport/ScriptedInstaller.php`
This file, updated in the release _following_ Zen Cart 2.0.1 via [this PR](https://github.com/zencart/zencart/pull/6498) correctly supplies an _encapsulated_ plugin its currently-installed version on any upgrade. While not required for the initial version of POSM's encapsulated version, it'll be required for any future upgrade. If your site runs on Zen Cart 1.5.8a, 2.0.0 or 2.0.1, you can safely replace the file with its [changed version](https://raw.githubusercontent.com/zencart/zencart/master/includes/classes/PluginSupport/ScriptedInstaller.php).
