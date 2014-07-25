# macports
_We recommend homebrew, since changes are more localised, if you know what you are doing, carry on._

Instructions last tested on Mavericks.




You will need MacPorts (http://www.macports.org).



### Install dependencies
```
sudo port selfupdate &&

sudo port install python27 &&

sudo port install py27-pip &&
sudo port install py27-virtualenv &&

sudo port install cairo +quartz +no_x11 &&
sudo port install pango +quartz &&
sudo port install py27-pygtk +quartz +no_x11
```

### Set python 2.7  as the default python, pip and virtualenv
```
sudo port select --set python python27 &&
sudo port select --set pip pip27 &&
sudo port select --set virtualenv virtualenv27
```


### Install virtualenvwrapper
```
sudo port install virtualenvwrapper
echo source /opt/local/Library/Frameworks/Python.framework/Versions/Current/bin/virtualenvwrapper.sh >> ~/.bash_profile

source /opt/local/Library/Frameworks/Python.framework/Versions/Current/bin/virtualenvwrapper.sh
```

Make a temporary directory to download all source files into, and then get the source itself.

```
mkdir ~/src
cd ~/src
git clone https://github.com/shoebot/shoebot.git
```

### Create virtualenv
```
mkvirtualenv shoebot-env
````

### Install shoebot
```
cd shoebot
install/setup_virtualenv.sh -c
```

### Test shoebot
```
sbot -w examples/demos/clock.bot
```



### Using shoebot in future
```
# Activate your virtualenv
workon shoebot-env


# Go to shoebot directory
cd ~/src/shoebot

# now use shoebot ..
sbot -w examples/demos/clock.bot
```


