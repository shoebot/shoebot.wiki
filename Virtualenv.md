# Running Shoebot in a virtualenv

Virtualenv lets you isolate python libraries from the global python installation and other python libraries.

If you want to develop with or on shoebot virtualenv and pip are a great way of doing it.


# Setup with virtualenvwrapper and provided scripts.

This is the easiest way to get started.


Install dependencies

    $ cd setup

    $ ./install_dependencies.sh

Create a virtualenv called shoebot in ~/.virtualenvs

    $ mkvirtualenv shoebot


Link in Gtk and install shoebot in the virtualenv:

    $ ./setup_virtualenv.sh shoebot

To use shoebot in the virtualenv

    $ workon shoebot



# Manual Setup with virtualenv (no virtualenvwrapper)

Before you start you need to install the system dependencies (Gtk etc) - see the README for more information.


To install a virtualenv environment

    $ virtualenv shoebot-env

Activate the virtualenv

    $ . shoebot-env/bin/activate

Your prompt will then change

    (shoebot-env) $

### Global Requirments

PyGtk doesn't support installation in a virtualenv and will need to be
installed using your usual package manager.

Once PyGtk is installed, symlinks to its libraries need to be created -
in Ubuntu 12.10 run the following command in the virtualenv:

    (shoebot-env) $ ln -sf /usr/lib/python2.7/dist-packages/{glib,gobject,cairo,gtk-2.0,pygtk.py,pygtk.pth} $VIRTUAL_ENV/lib/python2.7/site-packages

Install the Shoebot requirements:

    (shoebot-env) $ pip install -r requirements.txt

Install Shoebot in virtualenv:

    (shoebot-env) $ cd ..
    (shoebot-env) $ python setup.py



