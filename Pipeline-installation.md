1. Install and setup virtualenvwrapper.
    http://docs.python-guide.org/en/latest/dev/virtualenvs/ and configure https://virtualenvwrapper.readthedocs.io/en/latest/install.html#installation

        source /usr/local/bin/virtualenvwrapper.sh
        mkvirtualenv -p /usr/local/bin/python3 41p-lco

    This creates a sandboxed area for us to play in, probably located in `$HOME/.virtalenvs/`.  To enter the sandbox `workon 41p-lco`.

    The remainder of the installation will be from within the sandbox.

1. Install required libraries:

        pip install requests
        pip install numpy
        pip install astropy
        pip install astroquery
        pip install callhorizons

1. Download or clone the 41P-LCO package.

1. Configure `tgk-sync.py`.  Assuming you are on a unix-like system:

        mkdir ~/.config/41p-lco
        cd 41P-LCO/bin
        python3 tgk-sync.py --show-defaults > ~/.config/41p-lco/sync.cfg

    Then edit the new config file and set your default parameters.

3. install cfitsio package to uncompress LCO files
    https://heasarc.gsfc.nasa.gov/fitsio/fitsio_macosx.html

4. photometry: SEP package
    https://github.com/kbarbary/sep/blob/master/docs/tutorial.ipynb