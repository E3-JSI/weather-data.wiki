# Requirements
Weather library requires the following modules:
* [ecmwf-api](https://software.ecmwf.int/wiki/display/WEBAPI/Accessing+ECMWF+data+servers+in+batch) for querying the MARS dataset
* [pygrib](https://github.com/pzajec/pygrib) for reading and manipulating GRIB files

Library is implemented in Python and it requires the newest version of Python 2 together with the numpy package.

# Installation

* **virtual-env**:
For a clearer overview of the installed modules the use of [virtualenv](https://pypi.python.org/pypi/virtualenv) is recommended. 
* **ecmwf-api**:
Detailed instruction for ecmwf-api installation can be found [here](https://software.ecmwf.int/wiki/display/WEBAPI/Accessing+ECMWF+data+servers+in+batch) under the section **_Install client libraries_**
* **pygrib**:
Detailed instructions for pygrib module installation can be found [here](https://jswhit.github.io/pygrib/docs/index.html)

## Installation guide for Linux (tested on Ubuntu 16.04)
All the libraries and modules in this guide are installed in the directory _/home/weather/_.
First create the directory
```
~$ mkdir weather
~$ cd weather
```
Check the python version and install virtual-env:
```
~/weather$ python --version
Python 2.7.12
~/weather$ pip --version
pip 9.0.1
~/weather$ sudo pip install virtualenv
~/weather$ virtualenv --version
15.1.0
```
Create the virtual enviroment called **_weather-env_** and activate it:
```
~/weather$ virtualenv weather-env
~/weather$ source weather-env/bin/activate
```
Install numpy and ecmwf-api:
```
(weather-env) ~/weather$ pip install numpy 
(weather-env) ~/weather$ pip install https://software.ecmwf.int/wiki/download/attachments/56664858/ecmwf-api-client-python.tgz
```
Now we are set for accessing the MARS dataset through **weather.WeatherApi** interface - from downloading GRIB files. We need to install pygrib along with its dependencies to be able to read the data from the GRIB file using
**weather.WeatherExtractor** interface.

In order to install pygrib we first have to install [matplotlib](https://matplotlib.org/) with [basemap toolkit](https://matplotlib.org/basemap/). Detailed instructions are available [here](https://matplotlib.org/basemap/users/installing.html)
```  
(weather-env) ~/weather$ pip install matplotlib
(weather-env) ~/weather$ wget https://github.com/matplotlib/basemap/archive/v1.1.0.tar.gz 
(weather-env) ~/weather$ tar -xzf v1.1.0.tar.gz 
(weather-env) ~/weather$ cd basemap-1.1.0 
```
Basemap requires additional dependency [geos](https://trac.osgeo.org/geos/) whose source code is included in
basemap. We need to install geos first:
```
(weather-env) ~/weather/basemap-1.1.0$ cd geos-3.3.3
(weather-env) ~/weather/basemap-1.1.0/geos-3.3.3$ export GEOS_DIR=~/weather/
(weather-env) ~/weather/basemap-1.1.0/geos-3.3.3$ ./configure --prefix=$GEOS_DIR
(weather-env) ~/weather/basemap-1.1.0/geos-3.3.3$ make; make install
```
Now we can install basemap:
```
(weather-env) ~/weather/basemap-1.1.0/geos-3.3.3> cd ..
(weather-env) ~/weather/basemap-1.1.0> python setup.py install
```  





