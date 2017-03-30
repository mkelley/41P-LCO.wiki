Minions are the workers that together produce our science.  These are essentially functions that are passed one or more classes of data.  The minion either updates the data (i.e., append a row to a table) or generates its own output that is not passed back to the science module (e.g., plots for a website).

* Potential minion inputs.  Each item defines a class, one or more classes are passed to a minion.
    * Observation metadata:
        * Time (UTC), exposure time, filter name, and all other useful FITS header keys.
        * JPL/HORIZONS predicted location.
        * JPL/HORIZONS geometry: rh, Δ, phase, sun angle, velocity angle, etc.
    * Image: a single calibrated data frame.
        * Not flux calibrated (see Calibration parameters below).
        * Bad pixel map.
    * Stacked data: a single epoch of data, stacked to remove stars.
    * Sources: positions and photometry of all targets within an image.
    * Comet photometry: measured to date.
        * m(g'), m(r')
        * g'-r'
        * Afrho
    * Comet source id: best estimate of x, y and RA, Dec position of comet for each frame.
    * Calibration parameters: e.g., zero point magnitude.
* Potential minion outputs.
    * Nearly all of the above need a dedicated minion.
    * Background estimator.
    * Photometric calibration.
    * Outburst detection.
    * MPC-formatted astrometry.

See the [TGKScience project page](/mkelley/41P-LCO/projects/3) for the to-do list and progress.

## How to write a minion
* The best minions are small and focused on a particular product.
* The science pipeline is written in Python 3.  Refer to MSK for details.
* As an alternative to Python 3 code, write in whatever language.  The clearer (comments!) the better.  The more complete, the better.
* Please provide a test data set with expected outcomes appropriate for your minion.