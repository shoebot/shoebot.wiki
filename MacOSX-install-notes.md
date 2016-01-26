Warning: These installation instructions were moved here from the README as they are pretty old and probably outdated. Please leave a note in the issue tracker in case you're trying to get Shoebot to work in OSX, and we'll do our best to help.

## Preparation

Make sure XCode and the Command Line Tools are installed.

## Installation with MacPorts

With [MacPorts](http://www.macports.org) and Python 2.7:

    sudo port install py27-numpy -atlas
    sudo port install pango +quartz
    sudo port install librsvg py27-pil py27-cairo py27-gtk

MacPorts does not have the `python-rsvg` package, so SVG output won't work.

TODO: probably installing py27 packages and gnome-python-desktop would fix the missing python-rsvg problem.

## Installation with Homebrew

TODO