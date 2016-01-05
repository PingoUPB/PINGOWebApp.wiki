# Upgrade from PINGO 2.x to PINGO 3.x

First, backup your server, your database and the code you are using, in case you need to revert to the old version.
We suggest using an extra server to test the upgrade process and review the new release.

If you _have_ a local Git repository for your PINGO installation, make sure you committed any changes you made to the source files. Then, use our github upstream to "fetch" and then "pull" the updates using Git.

If Git finds conflicts with source files you edited and that changed in the release, review them manually (we suggest an editor) and then mark the files as resolved. If you are unsure, use our version. 
Most config files are the same and only changed slightly.

If you did _not_ use Git, clone our repository with the 2.x version you are running using git into a new folder, then copy all your PINGO files to this folder (overwriting all the files). Then, git will identify all the files you changed -- do a commit with your changes. Then fetch and pull the current version into this repository, so you can check and review all the source code that changed.

Make sure to review the general steps about running PINGO, you find in the `README` file; if you ran PINGO before, chances are high that your config files and environments are already setup.

Please also note the style changes in PINGO 3: Now, you can set several variables in the `app/assets/stylesheets/custom_bootstrap/variables.less` file, use your own logo, change the name of your university and more. Please refer to the [Style Guide Wiki page](https://github.com/PingoUPB/PINGOWebApp/wiki/Styling---Customization).

# Help

If you need help, find any bugs or wish to report feedback, please use our [Github Issue Tracker](https://github.com/PingoUPB/PINGOWebApp/issues/new). Support for open source installations via email is only provided with best efforts.

# Example screenshot

![Screenshot of PINGO 3.1 OS](http://i.imgsafe.org/9d7e5c6.png)