* Use separate branches for developing instead of the master
    * Fix the current project according to this
* The proper method to read fits files:
    *  _primary, info, control, *vis = fits.open('hsi_20020220_110600_1time_1energy.fits')
* for the moment
    * start with a fake map
    *  from that derive the visabilities
    * then go back and compare the map data

In the end we will have as many maps as there are time and energy bins in the input data