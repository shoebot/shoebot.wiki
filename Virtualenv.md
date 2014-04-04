## Running Shoebot in a virtualenv

Virtualenv lets you isolate python libraries from the global python installation and other python libraries. This way, you can experiment installing packages without fear of cluttering your system Python install.

### Setup with virtualenvwrapper

Using [virtualenvwrapper](https://pypi.python.org/pypi/virtualenvwrapper) is the easiest way to get started. First, install the necessary dependencies for Shoebot.

```bash
# Install Shoebot dependencies if you haven't already
cd install
./install_dependencies.sh
# Create a virtualenv called shoebot
mkvirtualenv shoebot
# Link in the GTK library and install Shoebot in the virtualenv
./setup_virtualenv.sh shoebot
# All done -- now, switch to the new virtualenv
workon shoebot
```

### Manual Setup without virtualenvwrapper

Before you start, you need to install the system dependencies (GTK in particular) -- see the README.md file for more information.

```bash
# make a new virtualenv environment
virtualenv shoebot-env
# activate it
source shoebot-env/bin/activate
```

Note how your prompt changes to indicate you're in your new environment.

    (shoebot-env) $

### Post-setup

Now, all you need is to install the necessary packages into the new environment. After activating it, use pip to take care of everything.

```bash
# get all packages
pip install -r requirements.txt
# now install Shoebot
cd ..
python setup.py install
```



### Global Requirements

PyGTK doesn't support installation in a virtualenv and will need to be installed using your usual package manager.

Once PyGTK is installed, symlinks to its libraries need to be created -- in Ubuntu 12.10 run the following command in the virtualenv:

    (shoebot-env) $ ln -sf /usr/lib/python2.7/dist-packages/{glib,gobject,cairo,gtk-2.0,pygtk.py,pygtk.pth} $VIRTUAL_ENV/lib/python2.7/site-packages
