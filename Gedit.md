# Installing the Gedit plugin

This Gedit plugin adds a menu to allow for running Shoebot scripts.
It will open a Shoebot window using the current document as the Shoebot code.

Run the following commands to add the plugin to Gedit

    $ cd shoebot/extensions/gedit3-plugin

    $ cp shoebotit* ~/.local/share/gedit/plugins -r

Restart Gedit. Navigate to Edit > Preferences > Plugins and activate the Shoebotit plugin.