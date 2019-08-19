## Note
The package can be used to download weather data from two different sources - namely ECMWF and OpenWeatherMap. Each source has its own set of dependencies - we do not need to install dependencies for ECMWF if we are only using OpenWeatherMap.

## Installation - ECMWF
The following dependencies are required:
* [eccodes](https://github.com/ecmwf/eccodes) + [eccodes-python](https://github.com/ecmwf/eccodes-python) for reading and manipulating GRIB files
* [ecmwf-api](https://confluence.ecmwf.int/display/WEBAPI/Access+ECMWF+Public+Datasets) for querying the MARS dataset

**Note:** eccodes-python is a replacement for pygrib used previously

### Installing eccodes
To install eccodes + eccodes-python please follow the instructions on [github page](https://github.com/ecmwf/eccodes) or [confluence](https://confluence.ecmwf.int//display/ECC/ecCodes+installation).
In some linux distributions eccodes can by simply installed with:
```
$ sudo apt-get install libeccodes0
```

### Installing ecmwf-api
```
$ pip install ecmwf-api-client
```

## Installation OpenWeatherMap (owm)
To query the OWM api we need to install the requests library
```
$ pip install requests
```

### Installing weather-data
Download the code from [git repository](https://github.com/JozefStefanInstitute/weather-data) as zip file and store it at ~/weather/weather-data-master.zip
```
~/weather/$ unzip weather-data-master.zip
~/weather/$ cd weather-data
~/weather/weather-data$ python setup.py install
```
Run the example:
```
~/weather/weather-data$ python example.py
```

