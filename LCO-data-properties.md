The LCO data can be accessed through the [LCO Observing Portal](https://lco.global/observe/). Co-investigators can get access by registering at [LCO](https://lco.global/observe/auth/accounts/register/), then send an email to Dennis Bodewits (dennis@astro.umd.edu).

LCO archive documentation is available at [https://lco.global/documentation/archive-documentation/](https://lco.global/documentation/archive-documentation/)

**API documentation** is available here: [https://developers.lco.global/pages/archive.html](https://developers.lco.global/pages/archive.html)

Every registered user is limited to 5000 requests a day. Searches and downloads count as individual requests.

**File name:**
The file name structure is: (site)(tel)-(instr)-YYYYMMDD-(frame)-(type)(red.level).fits

reduction levels:
e11 - quicklook data with current best calibration, usable available within 10 min of observation, deleted after a week.
e91 - final calibrated data, available at the end of the night.

time: YYYYMMDD: **local** date at start of night

**File format:**
Each file includes three extensions: the reduced image, the catalog of sources (CAT) detected by the [SEP photometry routine](https://sep.readthedocs.io/en/v1.0.x/) in a FITS binary table, and the bad pixel mask (BPM) in an array. The catalog lists the pixel positions (X, Y), semi-major and semi-minor axes (A, B), positions angles (THETA), fluxes and errors (FLUX, FLUXERR), sky coordinates (RA, DEC) of each source.

LCO data are compressed (*.fz). Python scripts and DS9 can work with this. For IDL, you will need to decompress the files first. To nstall CFITSIO:

Get cfitsio_latest.tar.gz from [https://heasarc.gsfc.nasa.gov/fitsio/fitsio_macosx.html](https://heasarc.gsfc.nasa.gov/fitsio/fitsio_macosx.html) , then:

    tar xzf cfitsio_latest.tar.gz
    cd cfitsio/
    ./configure
    make
    make install
    make funpack
    make fpack

You can now extract the files using

    funpack filename.fits.fz


