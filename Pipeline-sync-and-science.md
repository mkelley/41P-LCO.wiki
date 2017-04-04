# Configuration
The configuration file is located at `$HOME/.config/41p-lco/config.json`:

    # show the default configuration file:
    tgk-sync --show-defaults

    # show the current configuration:
    tgk-sync --show-config

# Sync
The default behavior is to search for any reduction level 11 or 91 data taken within the last day, and download new files to a local archive:

    # check archive for new observations within the past day, and download:
    tgk-sync

    # Search archive for all data taken since 2017-04-01:
    tgk-sync --start=2017-04-01

    # Search archive for all data taken between 2017-04-01 and 2017-04-04:
    tgk-sync --start=2017-04-01 --end=2017-04-04

    # Show all observations available in the archive, but do not download them:
    tgk-sync --start=2017-04-01 --no-download

In continuous sync mode, the archive is checked every two hours for new files:

    tgk-sync --continuous

# Science
Every >5 min, the science pipeline is run on the local archive.
1. Only the latest reduction level of the data is considered (i.e., 91 takes precedence over 11).
1. A processing history log (processing-history.csv) is kept.  Any new frames or updated frames are processed.
    1. The observation log is updated (observation-log.csv).
    1. The observing geometry is grabbed from JPL/HORIZONS and stored (goemetry.csv).
    1. The frame minions are run.
        1. *Calibrate*: Download a Pan-STARRS catalog for the field (calibrate/*.xml), and match with objects in the LCO pipeline catalog (calibrate/*csv).  The calibration offset (magnitudes) is estimated (calibrate.csv).
        1. *Background*: Measure the background with a sigma-clipped mean in each of the four corners of the image (100x100 pixels, after trimming), and all four corners concatenated together.
        1. *CometPhot*: Identify the comet (nearest-neighbor to the JPL ephemeris position) in the LCO catalog, undo the LCO background correction and use our own, and report comet fluxes in 1", 2", and 3" radius apertures (cometphot.csv).
        1. *CalComet*: Convert instrumental fluxes to apparent magnitudes (updates cometphot.csv).
        1. *PlotCometLoc*: Show the image (zscale and linear-log scale), marking the LCO object catalog positions, the JPL ephemeris position (using the LCO WCS), and the identified comet (plotcometloc/*png).
    1. *PlotCometPhot*: Plot calibrated comet photometry versus heliocentric distance (plotcometphot/*).
    1. *MegaTable*: Join all frame tables together into one rather large, but possibly convenient, table.
1. Sync the updated science directory with the web.