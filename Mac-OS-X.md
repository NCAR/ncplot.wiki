### Prerequisits ###
 * XCode, from Mac App Store.
 * XQuartz, as of Mountain Lion it is no longer bundled with MacOS.
 * OpenMotif, http://www.ist-inc.com/downloads/motif_download.html
 * netCDF (C and C++)
 * libpng if you want "Save PNG" to work.  See Makefile to toggle on/off.

Mountain Lion update.
 * XQuartz download for X11 is no longer bundled with MacOS.
 * Using [Homebrew](http://brew.sh/) instead of MacPorts now.

NetCDF:
> brew tap homebrew/science  
> brew install netcdf

See the Makefile for further directions (setenv JLOCAL /usr/local).
