Note - these instructions are out of date, shoebot needs Python 2.7.x it is advisable to use homebrew for this.



### Old Instructions

You will need MacPorts (http://www.macports.org) and Python 2.5.

```
sudo port install py25-numpy -atlas
sudo port install pango +quartz
sudo port install librsvg py25-pil py25-cairo py25-gtk
```

MacPorts does not have the python-rsvg package, so svg output won't work.

