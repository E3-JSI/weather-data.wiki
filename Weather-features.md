# Weather features

The API downloads the following weather features:

| name | short name | unit | description |
|---|---|---|---|
| Cloud base height                                   | m | cbh | Searching from the 2nd lowest model level upwards, the height of the level where cloud fraction becomes >1% and condensate content >1.E-6. |
| Maximum temperature at 2 metres in the last 6 hours | K | mx2t6 | Maximum temperature at 2 metres in the last 6 hours |
| Minimum temperature at 2 metres in the last 6 hours | K | mn2t6 | Minimum temperature at 2 metres in the last 6 hours |
| 10 metre wind gust in the last 6 hours              | m/s | 10fg6 | 10 metre wind gust in the last 6 hours |
| Surface pressure                                    | Pa | sp | Air pressure at ground level |
| Total column water vapour                           | kg/m^2 | tcwv | Vertically integrated water vapour |
| Snow depth                                          | m of water equivalent | sd | Depth of snow coverage |
| Snowfall                                            | m of water equivalent | sf | Convective + stratiform snowfall. Accumulated field. |
| Total cloud cover                                   | (0 - 1) | tcc | Total cloud cover derived from model levels using the model's overlap assumption |
| 2 metre temperature                                 | K | 2t | Temperature 2 m above the ground |
| Total precipitation                                 | m | tp | Height of water in one m^2 from percipitation. Convective precipitation + stratiform precipitation (CP +LSP). Accumulated field. |
| Pracipitytion type                                  | code table (see description) | ptype | Describes the type of precipitation at the surface at the validity time. A precipitation type is assigned wherever there is a non-zero value of precipitation in the model output field (however small). The precipitation type should be used together with the precipitation rate to provide, for example, indication of potential freezing rain events. Precipitation type (0-8) uses WMO Code Table 4.201 Values of ptype defined in the IFS: 0 = No precipitation, 1 = Rain, 3 = Freezing rain (i.e. supercooled), 5 = Snow, 6 = Wet snow (i.e. starting to melt), 7 = Mixture of rain and snow, 8 = Ice pellets |

[1] m of water equivalent