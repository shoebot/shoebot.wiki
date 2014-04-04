You will need MacPorts (http://www.macports.org) and Python 2.5.

```
sudo port install py25-numpy -atlas
sudo port install pango +quartz
sudo port install librsvg py25-pil py25-cairo py25-gtk
```

MacPorts does not have the python-rsvg package, so svg output won't work.

