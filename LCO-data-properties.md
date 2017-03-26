https://lco.global/documentation/archive-documentation/

File name:
The file name structure is: (site)(tel)-(instr)-YYYYMMDD-(frame)-(type)(red.level).fits

red.level:
e11 - quicklook data with current best calibration, usable available within 10 min of observation, deleted after a week.
e91 - final calibrated data, available at the end of the night.

YYYYMMDD: **local** date at start of night

File format:
Each file includes three extensions: the reduced image, the catalog of sources (CAT) detected by SEP in a FITS binary table, and the bad pixel mask (BPM) in an array. The catalog lists the pixel positions (X, Y), semi-major and semi-minor axes (A, B), positions angles (THETA), fluxes and errors (FLUX, FLUXERR) of each source.

API documentation is available here: https://developers.lco.global/pages/archive.html

We are limited to 5000 requests a day. Searches and downloads count as individual requests.

LCO data are compressed (*.fz). Python scripts and DS9 can work with this. For IDL, you will need to decompress the files first. Install CFITSIO:


How to install CFITSIO on Mac OS X

Get cfitsio_latest.tar.gz from https://heasarc.gsfc.nasa.gov/fitsio/fitsio_macosx.html , then:

  $ tar xzf cfitsio_latest.tar.gz

  $ cd cfitsio/

  $ ./configure

  $ make

  $ make install

$ make funpack

$ make fpack

You can now extract the files using

$ funpack filename.fits.fz