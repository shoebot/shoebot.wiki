

## Problems with the Gedit plugin

### The plugin does not activate!

Run Gedit from the command line so that you can see debug messages.

If you see one of these warnings:

* `** (gedit:3830): WARNING **: Could not load Gedit repository: Typelib file for namespace 'GtkSource', version '3.0' not found`
* `ImportError: cannot import name Gedit` 

Try installing the `gir1.2-gtksource-3.0` package:

    sudo apt-get install gir1.2-gtksource-3.0

[source](http://askubuntu.com/a/414592)

