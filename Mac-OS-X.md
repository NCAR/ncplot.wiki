### Prerequisits ###
 * XCode, from Mac App Store.
 * [XQuartz](http://www.xquartz.org/).
 * OpenMotif, http://www.ist-inc.com/motif/download/openmotif_download.html
 * netCDF (C and C++)
 * libpng if you want "Save PNG" to work.  See Makefile to toggle on/off.

Mountain Lion update.
 * [XQuartz](http://www.xquartz.org/) download for X11 is no longer bundled with Mac OS.
 * Using [Homebrew](http://brew.sh/) instead of MacPorts now.

NetCDF:
> brew tap homebrew/science  
> brew install netcdf

See the Makefile for further directions (setenv JLOCAL /usr/local).
