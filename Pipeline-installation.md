1. Install and setup [virtualenvwrapper](http://docs.python-guide.org/en/latest/dev/virtualenvs/#virtualenvwrapper) and configure:

        source /usr/local/bin/virtualenvwrapper.sh
        mkvirtualenv -p /usr/local/bin/python3 41p-lco

    This creates a sandboxed area for us to play in, probably located in `$HOME/.virtalenvs/`.  To enter the sandbox `workon 41p-lco`.

    The remainder of the installation will be from within the sandbox.

    If you normally set your `$PYTHONPATH` environment variable, you may want to have it removed when starting the virtualenv.  Add `unset PYTHONPATH` near the bottom of the `$HOME/.virtalenvs/41p-lco/bin/activate` script.

1. Install required libraries:

        pip install numpy scipy astropy photutils requests callhorizons matplotlib pyyaml scikit-image

1. Download or clone the 41P-LCO package.  Install:

        python3 setup.py install

   With the virtualenv setup, and the pipeline installed, the sync and science scripts can be run from anywhere on your system:

        workon 41p-lco
        tgk-sync --help
        tgk-science --help
        deactivate  # when done to unload the virtualenv

1. Configure the 41P-LCO package.  Assuming you are on a unix-like system:

        mkdir ~/.config/41p-lco
        tgk-sync --show-defaults > ~/.config/41p-lco/config.json

1. Edit the config file `~/.config/41p-lco/config.json` and set your login credentials, target folders, etc.

1. Install cfitsio package if you want to uncompress LCO files outside of the pipeline.  For Mac users:
    https://heasarc.gsfc.nasa.gov/fitsio/fitsio_macosx.html

