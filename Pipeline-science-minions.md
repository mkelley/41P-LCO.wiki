Minions are the workers that together produce our science.  These are essentially functions that are passed one or more classes of data.  The minion can update data (i.e., append a row to a table) or generate its own output (e.g., plots for a website).

* Potential minion inputs.  Each item defines a class, one or more classes are passed to a minion, or the minion may load data on its own.
    * Observation metadata *(implemented)*:
        * Time (UTC), exposure time, filter name, and other useful FITS header keys.
    * Comet geometry from JPL/HORIZONS *(implemented)*:
        * predicted RA, Dec
        * rh, Δ, phase
        * sun angle, velocity angle
    * Image data *(implemented)*:
        * Image.data - the image array in ADU.
        * Image.bpm - the bad pixel map.
        * Image.cat - the LCO object catalog as a `Table`.
    * Comet photometry, frame-by-frame *(partially implemented)*:
        * x, y position of target
        * background estimates used
        * flux & uncertainty for various aperture sizes
        * apparent magnitude & uncertainty for various aperture sizes
        * Afrho *(not implemented)*
    * Background *(implemented)*:
        * Use sigma-clipped mean
        * Estimates of background in each of the four image corners
        * A mean background simultaneously considering all corners
    * Calibration parameters *(implemented)*:
        * Number of objects in downloaded PS1 catalog
        * Number of matches between LCO and PS1 catalogs, after match cleaning
        * Stats on match separations
        * Stats on calibration offset (m_PS1 - m_inst)
    * Stacked data: a single epoch of data, stacked to remove stars.
    * Comet source id: best estimate of x, y and RA, Dec position of comet for each frame.

See the [TGKScience project page](/mkelley/41P-LCO/projects/3) for the to-do list and progress.

## How to write a minion
* The best minions are small and focused on a particular product.
* Does your minion run on each frame or on the aggregate dataset (i.e., data tables)?
* The science pipeline is written in Python 3.  Refer to MSK for details.
* As an alternative to Python 3 code, write in whatever language.  The clearer (comments!) the better.  The more complete, the better.
* Consider providing a test data set with expected outcomes appropriate for your minion.