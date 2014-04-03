## Running Shoebot in a virtualenv

Virtualenv lets you isolate python libraries from the global python installation and other python libraries.

If you want to develop with or on shoebot virtualenv and pip are a great way of doing it.


## Setup with virtualenvwrapper

This is the easiest way to get started. First, install the necessary dependencies.

    $ cd setup
    $ ./install_dependencies.sh

Create a virtualenv called shoebot in `~/.virtualenvs`.

    $ mkvirtualenv shoebot

Link in the GTK library and install Shoebot in the virtualenv:

    $ ./setup_virtualenv.sh shoebot

All done -- now, to use shoebot in the virtualenv, just type

    $ workon shoebot

# Manual Setup without virtualenvwrapper)

Before you start, you need to install the system dependencies (GTK in particular) -- see the README for more information.

Install a virtualenv environment:

    $ virtualenv shoebot-env

Activate the virtualenv:

    $ source shoebot-env/bin/activate

Your prompt will then change.

    (shoebot-env) $

### Global Requirements

PyGTK doesn't support installation in a virtualenv and will need to be installed using your usual package manager.

Once PyGTK is installed, symlinks to its libraries need to be created -- in Ubuntu 12.10 run the following command in the virtualenv:

    (shoebot-env) $ ln -sf /usr/lib/python2.7/dist-packages/{glib,gobject,cairo,gtk-2.0,pygtk.py,pygtk.pth} $VIRTUAL_ENV/lib/python2.7/site-packages

Install the Shoebot requirements:

    (shoebot-env) $ pip install -r requirements.txt

And now install Shoebot in your virtualenv:

    (shoebot-env) $ cd ..
    (shoebot-env) $ python setup.py



