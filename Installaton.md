### Requirements
weather-data library requires the following modules:
* [ecmwf-api](https://software.ecmwf.int/wiki/display/WEBAPI/Accessing+ECMWF+data+servers+in+batch) for querying the MARS dataset
* [pygrib package](https://github.com/pzajec/pygrib) for reading and manipulating GRIB files

library is implemented in Python 2 and it requires at least [Python 2.7.2](htts://www.python.org/download/releases/2.7.2/) or newer.

TODO

For a clearer overview of the installed modules use of [virtualenv](https://pypi.python.org/pypi/virtualenv) is recommended.

#### ecmwf-api
Instructions for ecmwf-api installation can be found [here](https://software.ecmwf.int/wiki/display/WEBAPI/Accessing+ECMWF+data+servers+in+batch) (section **_Install client libraries_**)
#### pygrib
Instructions for ecmwf-api installation can be found [here](https://jswhit.github.io/pygrib/docs/index.html)







# Requirements
* Python v2.7 or higher
* [ecmwf-api-client](https://software.ecmwf.int/wiki/display/WEBAPI/Accessing+ECMWF+data+servers+in+batch)
* [pygrib](https://github.com/jswhit/pygrib)

# Installation guide
## Linux
Let's first create a directory (let it be /home/weather)

### virtualenv setup
You can read more about virtual environment [here](http://docs.python-guide.org/en/latest/dev/virtualenvs/) 
```    
~/weather> pip install virtualenv
~/weather> virtualenv weather-env
``` 
### ecmwf-api-client setup
You can find the setup instructions [here](https://software.ecmwf.int/wiki/display/WEBAPI/Accessing+ECMWF+data+servers+in+batch)
```  
~/weather> source weather-env/bin/activate # activate virtual enviroment
(weather-env) ~/weather> pip install https://software.ecmwf.int/wiki/download/attachments/56664858/ecmwf-api-client-python.tgz
```  
### pygrib setup
You can find full instructions [here](https://jswhit.github.io/pygrib/docs/index.html)
In order to install pygrib we first have to install [matplotlib](https://matplotlib.org/) with [basemap toolkit](https://matplotlib.org/basemap/). Detailed instructions are available [here](https://matplotlib.org/basemap/users/installing.html)
```  
(weather-env) ~/weather> pip install numpy 
(weather-env) ~/weather> pip install matplotlib

(weather-env) ~/weather> wget https://github.com/matplotlib/basemap/archive/v1.1.0.tar.gz # download basemap tar.gz
(weather-env) ~/weather> tar -xzf v1.1.0.tar.gz # untar to ~/weather/basemap-1.1.0
(weather-env) ~/weather> cd basemap-1.1.0 

(weather-env) ~/weather/basemap-1.1.0> cd geos-3.3.3
(weather-env) ~/weather/basemap-1.1.0/geos-3.3.3> export GEOS_DIR=~/weather/
(weather-env) ~/weather/basemap-1.1.0/geos-3.3.3> ./configure --prefix=$GEOS_DIR
(weather-env) ~/weather/basemap-1.1.0/geos-3.3.3> make; make install

(weather-env) ~/weather/basemap-1.1.0/geos-3.3.3> cd ..
(weather-env) ~/weather/basemap-1.1.0> python setup.py install # install basemap
```  





