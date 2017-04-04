# Configuration
The configuration file is located at `$HOME/.config/41p-lco/config.json`:

    # show the default configuration file:
    tgk-sync --show-defaults

    # show the current configuration:
    tgk-sync --show-config

# Sync
Synchronize the LCO archive with a local directory.  The default behavior is to search for any reduction level 11 or 91 data taken within the last day, and download new files:

    # check archive for new observations within the past day, and download:
    tgk-sync

    # Search archive for all data taken since 2017-04-01:
    tgk-sync --start=2017-04-01

    # Search archive for all data taken between 2017-04-01 and 2017-04-04:
    tgk-sync --start=2017-04-01 --end=2017-04-04

    # Show all observations available in the archive, but do not download them:
    tgk-sync --start=2017-04-01 --no-download

    # If raw data or some other reduction level is also needed:
    tgk-sync --rlevels=00,11,91

In continuous sync mode, the archive is checked every two hours for new files:

    tgk-sync --continuous

# Science
Run the science pipeline.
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
    1. Next, the table minions are run:
        1. *PlotCometPhot*: Plot calibrated comet photometry versus heliocentric distance (plotcometphot/*).
        1. *MegaTable*: Join all frame tables together into one rather large, but possibly convenient, table.
1. Sync the updated science directory with the web.

Command-line summary:

    # The default behavior is to run the science pipeline once:
    tgk-science

    # Limit the data to reduction level 91.  This will not delete prior e11 results unless
    # e91 data supersedes it:
    tgk-science --rlevel=91

    # Rerun the entire pipeline on all files
    tgk-science --reprocess=all

    # Show available minions:
    tgk-science --show-minions

    # Rerun a single minion
    tgk-science --reprocess=plotcometloc

In continuous sync mode, the local archive is checked every >5 min for updated files:

    tgk-science --continuous