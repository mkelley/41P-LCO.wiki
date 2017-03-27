Minions are the workers that together produce our science.  These are essentially functions that are passed one or more classes of data.  The minion either updates the data (i.e., append a row to a table) or generates its own output that is not passed back to the science module (e.g., plots for a website).

* Potential minion inputs.
    * Image: a single calibrated data frame with metadata.
        * JPL/HORIZONS predicted location.
        * Observation time (UTC), exposure time, filter name, and all other FITS header keys.
    * Stacked data: a single epoch of data, stacked to remove stars.
    * Comet geometry: rh, Δ, phase, sun angle, velocity angle, etc.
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