1. Install and setup virtualenvwrapper.
http://docs.python-guide.org/en/latest/dev/virtualenvs/
```
source /usr/local/bin/virtualenvwrapper.sh
mkvirtualenv -p /usr/local/bin/python3 41p-lco
```
This creates a sandboxed area for us to play in, probably located in `$HOME/.virtalenvs/`.  To enter the sandbox `workon 41p-lco`.

The remainder of the installation will be from within the sandbox.

2. Install required libraries:
```
pip install requests
pip install numpy
pip install astropy
pip install astroquery
pip install callhorizons
```

3. Create download configuration file `$HOME/.config/41p-lco/userdata.dat`:
```
username    = your@email
password    = blah
datafolder  = /full/path/to/your/data/folder
proposals   = LCO2016B-109
```
Do not use "~" or "$HOME" etc. in the paths.  Do not use spaces either.

3. install cfitsio package to uncompress LCO files
https://heasarc.gsfc.nasa.gov/fitsio/fitsio_macosx.html

4. photometry: SEP package
https://github.com/kbarbary/sep/blob/master/docs/tutorial.ipynb