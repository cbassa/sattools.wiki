General installation instructions
-------

* Clone locally the code repository
* Install common dependencies
  * gfortran
  * gcc
  * libpng-dev
  * libx11-dev
  * libjpeg-dev 
  * libexif-dev
* Build & install required libraries
  * qfits-5.2.0: ftp://ftp.eso.org/pub/qfits/qfits-5.2.0.tar.gz
  * pgplot-5.2.2: http://www.astro.caltech.edu/~tjp/pgplot/
  * gsl-1.15: ftp://ftp.gnu.org/gnu/gsl/gsl-1.15.tar.gz 
  * wcslib-2.9: http://www.epta.eu.org/~bassa/wcslib-2.9.tar
* Run `make` on the sattools folder

* Helper scripts install_dependencies.sh and install_sattools.sh are available at scripts directory.
  You can try run these scripts to install or use them as install guide.
  Note that install_dependencies.sh needs to be run with admin privileges (sudo ./install_dependencies.sh).

* If you re-run install_sattools.sh you should previously rmdir sattools directory or otherwise souces
  will not be fetched even if they are not present at that dir