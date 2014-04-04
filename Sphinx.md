First, be sure to follow the [virtualenv instructions](https://github.com/shoebot/shoebot/wiki/Virtualenv), as that will make your life much easier.

In order to build the docs, we have to install Sphinx and its Shoebot extension for the visual example output.

```bash
pip install sphinx
cd extensions/sphinx-doc
python setup.py install
```

Now, to generate the docs:

```bash
cd ../../doc
make html
```