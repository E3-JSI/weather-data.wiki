Each request has several mandatory and optional parameters.

## Mandatory parameters
* **date (range):** The date or the start/end dates of the dataset.
* **time:** Selection of the time of day when the data and forecasts are computed. Either 00:00:00 or 12:00:00.
* **step:** Time(s) in hours for which the data is returned. Values can be in [0,1,2,...,89] u [90,93,96,...,141] u [144,150,156,...,240]. 

## Optional parameters
* **area:** The latitude/longitude boundaries of the area for which the data is returned.
* **resolution:** The latitude/longitude resolution for which the data is returned. The values are in degrees, for example: [0.125, 0.125] for roughly 15km x 15km grid.