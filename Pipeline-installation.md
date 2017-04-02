1. Install and setup virtualenvwrapper.
    http://docs.python-guide.org/en/latest/dev/virtualenvs/ and configure https://virtualenvwrapper.readthedocs.io/en/latest/install.html#installation

        source /usr/local/bin/virtualenvwrapper.sh
        mkvirtualenv -p /usr/local/bin/python3 41p-lco

    This creates a sandboxed area for us to play in, probably located in `$HOME/.virtalenvs/`.  To enter the sandbox `workon 41p-lco`.

    The remainder of the installation will be from within the sandbox.

    If you normally set your `$PYTHONPATH` environment variable, you may want to have it removed when starting the virtualenv.  Add `unset PYTHONPATH` near the bottom of the `$HOME/.virtalenvs/41p-lco/bin/activate` script.

1. Install required libraries:

        pip install numpy astropy requests callhorizons matplotlib pyyaml

1. Download or clone the 41P-LCO package.  Install:

        python3 setup.py install

1. Configure the 41P-LCO package.  Assuming you are on a unix-like system:

        mkdir ~/.config/41p-lco
        cd 41P-LCO/bin
        tgk-sync --show-defaults > ~/.config/41p-lco/config.json

1. Edit the config file `~/.config/41p-lco/config.json` and set your login credentials, target folders, etc.

1. Install cfitsio package if you want to uncompress LCO files outside of the pipeline
    https://heasarc.gsfc.nasa.gov/fitsio/fitsio_macosx.html

1. photometry: SEP package???
    https://github.com/kbarbary/sep/blob/master/docs/tutorial.ipynb