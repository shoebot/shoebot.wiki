## Running Shoebot in a virtualenv

Virtualenv lets you isolate python libraries from the global python installation and other python libraries. This way, you can experiment installing packages without fear of cluttering your system Python install.

### Setup with virtualenvwrapper

Using [virtualenvwrapper](https://pypi.python.org/pypi/virtualenvwrapper) is the easiest way to get started. First, install the necessary dependencies for Shoebot.

```bash
# Install Shoebot dependencies if you haven't already
cd install
./install_dependencies.sh
# Create a new virtualenv
mkvirtualenv shoebot-env
# Link in the GTK library and install Shoebot in the virtualenv
./setup_virtualenv.sh shoebot-env
# All done -- now, switch to the new virtualenv
workon shoebot-env
```

### Manual Setup without virtualenvwrapper

Before you start, you need to install the system dependencies (GTK in particular) -- see the README.md file for more information.

```bash
# make a new virtualenv environment
virtualenv shoebot-env
# activate it
source shoebot-env/bin/activate
# Link in the GTK library and install Shoebot in the virtualenv
./setup_virtualenv.sh shoebot-env
```

Note how your prompt changes to indicate you're in your new environment.

    (shoebot-env) $

