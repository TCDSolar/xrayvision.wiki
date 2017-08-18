Attendees:
@samaloney, @pgabor

Topics:

* Review To Do's from last meeting
* Project [issues](https://github.com/sunpy/xrayvision/issues)
* CLEAN ?
* Close the loop from `sunpy.map.Map` to visibilities and back again
  * will need to extend current [`dft_map`](https://github.com/sunpy/xrayvision/blob/master/xrayvision/Visibillity.py#L90) and [`idft_map`](https://github.com/sunpy/xrayvision/blob/master/xrayvision/Visibillity.py#L127) to handle data which is not centred on 0, 0
  * the Map info should match, i.e. crpix, crval etc
* FITS vis files
  * Make a back projection
  * Run CLEAN
  * Export CLEANed vis in FITS file
* Travis Build
  * Remove all python 2 builds
  * Can run travis on personal branch
  * Run tests, linters etc
* Documentation
  * Locally build docs `python setup.py build_docs`
  * Need to add more documentation following SunPy/Astropy conventions

  
To Do (Specific, Measurable, Assignable, Realistic, Time-related or SMART):
- [ ]