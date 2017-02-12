This repository is built on Py6S and therefore has the same [dependencies](http://py6s.readthedocs.io/en/latest/installation.html).

The **executables** required are:

Python 3.x
6S v1.1 (installation instructions [here](http://py6s.readthedocs.io/en/latest/installation.html).)

(i.e. 6S is the radiative transfer code used to model the atmosphere)

The **Python Modules** are:

* nose
* numpy
* scipy
* matplotlib
* python-dateutil
* pysolar v0.6 (optional: only required for setting the geometry from a location and time)
* pandas (optional: only required for importing AERONET data)
* ipython (recommended)

My suggestion would be to install [Anaconda](https://docs.continuum.io/anaconda/install). This will install the conda package manager, which makes installing prerequisites a piece of cake.

**Coming soon!** Py6S itself will be available through the conda package manager according to [Robin Wilson](https://github.com/robintw)