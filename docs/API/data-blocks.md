# Data Blocks

This page describes every field returned in the Pirate Weather API JSON response, including all top-level data blocks and the individual data point properties available within them.

### Data Block
The API returns a JSON object with the following properties

### latitude
The requested latitude.

### longitude
The requested longitude.

### timezone
Ex. `America/Toronto`. The timezone name for the requested location. This is used to determine when the `hourly` and `daily` blocks start and calculating the text summaries.

### offset
The timezone offset from UTC in hours at the requested time.

### elevation
The height above sea level of the requested location, from the ETOPO1 elevation dataset, in feet for `us` units and metres for all other units.

### currently
A block containing the current weather for the requested location.

### minutely
A block containing the minute-by-minute precipitation forecast for the next hour, as 61 entries starting at the current minute.

### hourly
A block containing the hour-by-hour forecasted conditions for the next 48 hours. If `extend=hourly` is used then the hourly block gives hour-by-hour forecasted conditions for the next 168 hours.

### day_night
A block containing a day and night forecast for today and the next 7 days. It is only returned when `include=day_night_forecast` is used. The day portion of the forecast is calculated from 6:00 am to 5:59 pm and the night portion is calculated from 6:00 pm to 5:59 am the next day. The data is included as a 16 item list, alternating between the day and night forecast starting from the current day.

### daily
A block containing the day-by-day forecasted conditions for today and the next 7 days (8 entries).

### alerts
A block containing any severe weather alerts if any for the current location.

### flags
A block containing miscellaneous data for the API request.

### Data Point

#### apparentTemperature
Temperature adjusted for wind, humidity and solar radiation, based on the [Steadman 1994](http://www.bom.gov.au/jshess/docs/1994/steadman.pdf) approach used by the Australian Bureau of Meteorology. Implemented using the [Breezy Weather approach](https://github.com/breezy-weather/breezy-weather/discussions/1085#discussioncomment-9734935) with solar radiation, which follows this equation:

$$ AT = Ta + 0.348 × e − 0.70 × ws + 0.70 × Q / (ws + 10) − 4.25 $$

$$ e = rh / 100 × 6.105 × exp(17.27 × Ta / (237.7 + Ta)) $$

- $Ta$ is the ambient temperature in °C
- $rh$ is the relative humidity in %
- $ws$ is the wind speed in m/s
- $Q$ is 0.1 × the solar radiation in W/m^2

If no solar radiation is available, $AT = Ta + 0.33 × e − 0.70 × ws − 4.00$ is used instead.

This equation produces results that are similar to heat index and wind chill values.

!!! info "Hourly values without `version=2`"
    Without `version=2`, `apparentTemperature` in the `hourly` block is not calculated with this equation. It is the weather model's own "feels like" temperature, the same value `version=2` returns as [`feelsLike`](#feelslike), and it can differ from the equation by a few degrees. `currently`, `day_night` and `daily` use the equation with either version.

#### apparentTemperatureMax
**Only on `daily`**. The maximum "feels like" temperature during a day, from midnight to midnight.

#### apparentTemperatureMaxTime
**Only on `daily`**. The time (in UTC) that the maximum "feels like" temperature occurs during a day, from 12:00 am to 11:59 pm.

#### apparentTemperatureMin
**Only on `daily`**. The minimum "feels like" temperature during a day, from 12:00 am to 11:59 pm.

#### apparentTemperatureMinTime
**Only on `daily`**. The time (in UTC) that the minimum "feels like" temperature occurs during a day, from 12:00 am to 11:59 pm.

#### apparentTemperatureHigh
**Only on `daily`**. The maximum "feels like" temperature during the daytime, from 6:01 am to 6:00 pm.

#### apparentTemperatureHighTime
**Only on `daily`**. The time of the maximum "feels like" temperature during the daytime, from 6:01 am to 6:00 pm.

#### apparentTemperatureLow
**Only on `daily`**. The minimum "feels like" temperature overnight, from 6:01 pm to 6:00 am the next day.

#### apparentTemperatureLowTime
**Only on `daily`**. The time of the minimum "feels like" temperature overnight, from 6:01 pm to 6:00 am the next day.

#### cape
The Convective Available Potential Energy measured in J/kg.

#### capeMax
**Only on `daily`.** The maximum `cape` for the day.

#### capeMaxTime
**Only on `daily`.** The time in which the maximum `cape` occurs represented in UNIX time.

#### convectiveInhibition
**Only on `currently`, `hourly` and `day_night`**. The convective inhibition (CIN) in J/kg.

#### convectiveInhibitionMax
**Only on `daily`.** The maximum (least inhibiting) `convectiveInhibition` for the day.

#### convectiveInhibitionMaxTime
**Only on `daily`.** The time in which the maximum `convectiveInhibition` occurs represented in UNIX time.

#### cloudCover
Percentage of the sky that is covered in clouds. This value will be between 0 and 1 inclusive.

#### currentDayIce
**Only on `currently`**. The ice precipitation that has accumulated so far during the day, from midnight until the forecast request time.

#### currentDayLiquid
**Only on `currently`**. The liquid precipitation that has accumulated so far during the day, from midnight until the forecast request time.

#### currentDaySnow
**Only on `currently`**. The snow precipitation that has accumulated so far during the day, from midnight until the forecast request time.

#### dawnTime
**Only on `daily`**. The time of civil dawn, when the sun is 6 degrees below the horizon before sunrise. Calculated from [Astral dawn defaults](https://astral.readthedocs.io/en/latest/package.html?highlight=dawn#astral.sun.dawn).

#### dewPoint
The temperature the air needs to be cooled to (assuming constant pressure) in order to reach a relative humidity of 100%. This value is represented in degrees Celsius or Fahrenheit depending on the requested `units`. [See this resource for more information.](https://www.weather.gov/arx/why_dewpoint_vs_humidity)

#### duskTime
**Only on `daily`**. The time of civil dusk, when the sun is 6 degrees below the horizon after sunset. Calculated from [Astral dusk defaults](https://astral.readthedocs.io/en/latest/package.html?highlight=dusk#astral.sun.dusk).

#### feelsLike
**Only returned when `version=2`**. The apparent temperature from the NBM or GFS models. For future-date hours that only CFS covers, it is calculated from the CFS temperature, humidity, wind and solar radiation.

#### fireIndex
**Only on `currently`, `hourly` and `day_night`.** The [Fosberg Fire Weather Index](https://www.spc.noaa.gov/exper/firecomp/INFO/fosbinfo.html), calculated from temperature, relative humidity, and wind speed. The API converts these inputs internally to the units used by the Fosberg formula, applies the equilibrium moisture model, and returns a 0-100 style index clipped to the API's normal fire index bounds. This index deals only with weather conditions, not fuels, and so a high index area is not necessarily high risk for fires. If any required input is unavailable, this may return -999.

#### fireIndexMax
**Only on `daily`.** The maximum hourly `fireIndex` for the given day.

#### fireIndexMaxTime
**Only on `daily`.** The time when the maximum hourly `fireIndex` occurs represented in UNIX time.

#### humidity
Relative humidity expressed as a value between 0 and 1 inclusive. This is a percentage of the actual water vapour in the air compared to the total amount of water vapour that can exist at the current temperature. [See this resource for more information.](https://www.sciencedirect.com/topics/agricultural-and-biological-sciences/relative-humidity)

#### iceAccumulation
**Only on `hourly`, `day_night` and `daily`**. The amount of ice precipitation expected to fall over an hour or a day expressed in centimetres or inches depending on the requested `units`. 

### iceIntensity
The intensity of ice precipitation (liquid water equivalent) expressed in millimetres per hour or inches per hour depending on the requested `units`. In the `daily` block this is the average for the day. When using data from GEFS/ECMWF, note that for currently/ minutely blocks, modelled intensity is used directly (where available). For hourly/ daily blocks, accumulation is used as the underlying source for this field.


### iceIntensityMax
**Only on `day_night` and `daily`**. The maximum ice intensity for the given day.

#### icon
One of a set of icons to provide a visual display of what's happening. This could be one of: 
`clear-day, clear-night, thunderstorm, rain, snow, sleet, wind, fog, cloudy, partly-cloudy-day and partly-cloudy-night` and may include `hail` in the future. In some rare cases the API may return `none` as an icon which could be defined as Not Available.

If `icon=pirate` is added as a query string parameter the icon set is expanded to include:

* `mostly-clear-day`
* `mostly-clear-night`
* `mostly-cloudy-day`
* `mostly-cloudy-night`
* `possible-rain-day`
* `possible-rain-night`
* `possible-snow-day`
* `possible-snow-night`
* `possible-sleet-day`
* `possible-sleet-night`
* `possible-precipitation-day`
* `possible-precipitation-night`
* `possible-thunderstorm-day`
* `possible-thunderstorm-night`
* `precipitation`
* `drizzle`
* `light-rain`
* `heavy-rain`
* `flurries`
* `light-snow`
* `heavy-snow`
* `very-light-sleet`
* `light-sleet`
* `heavy-sleet`
* `breezy`
* `dangerous-wind`
* `mist`
* `haze`
* `smoke`
* `mixed`

Note that `smoke` and `haze` may be moved to the default icon set in the future, at which point they will be removed from this expanded list.

The daily icon is calculated between 6:00 am and 6:00 am the next day local time (midnight to midnight for Time Machine and future-date requests). The `day_night` icons use the 6:00 am to 6:00 pm and 6:00 pm to 6:00 am halves of the day.

##### Currently and Hourly:

* **Precipitation:** if the precipitation probability is at least 25% and there is more than 0.02 mm of rain or ice, or at least 0.2 mm of snow (or the matching per-type intensity is above 0.02 mm/h, 0.2 mm/h for snow), then the precipitation type is used. `ice` (freezing rain) is shown as `sleet` and `mixed` is shown as `sleet` unless `icon=pirate` is used. With `icon=pirate`, possible mixed precipitation uses the `possible-sleet-day` or `possible-sleet-night` icon. The `currently` icon always uses a probability of 100%, and precipitation below these amounts is treated as no precipitation rather than possible precipitation.
	* `thunderstorm` replaces the precipitation icon when a stability score built from CAPE, lifted index, convective inhibition, vertical velocity, K-index, dew point depression and the precipitation probability is high enough. For the `currently` icon, a satellite lightning strike within 15 km (the strikes counted by `lightningCount`) also forces `thunderstorm` when any precipitation is detected, even if it is too light to show on its own. This applies to every API version, even though `lightningCount` itself is only returned with `version=2`. Full code can be viewed in the [thunderstorm prediction implementation](https://github.com/Pirate-Weather/pirate-weather-code/blob/dev/API/PirateTextHelper.py).
* **Visibility:** fog and mist are only used when winds are below 6.7056 m/s. With the default icon set smoke, mist and haze use the `fog` icon.
	* `fog` if visibility is less than 1 km and the temperature is within 2°C of the dew point.
	* `smoke` if visibility is less than 5 km and smoke is at least 25 µg/m<sup>3</sup>.
	* `mist` if visibility is less than 5 km and the temperature is within 3°C of the dew point.
	* `haze` if visibility is less than 5 km and the temperature is more than 3°C above the dew point.
* If winds are at least 6.7056 m/s, then `wind`.
* If cloud cover is greater than 87.5%, then `cloudy`.
* If cloud cover is greater than 37.5% and less than or equal to 87.5%, then `partly-cloudy-day` or `partly-cloudy-night`.
* If cloud cover is 37.5% or less, then `clear-day` or `clear-night`.

##### Daily and Day/Night:

With the daily summaries being introduced in version 2.7 the day icon now considers the day as a whole rather than using daily averages. The day is split into periods (morning, afternoon, evening and overnight) and each condition is checked per period. Conditions that last for the whole day are shown first, then the condition that starts earliest, and if two start in the same period then precipitation and thunderstorms come before visibility, which comes before wind, which comes before cloud cover. The cloud cover icons will only be shown as long as no other conditions are forecasted for the day.

**Precipitation**

* A period has precipitation if it has more than 0.2 mm of rain, sleet or freezing rain (0.25 mm for the `day_night` halves) or more than 2.5 mm of snow.
* The day needs at least 0.1 mm of total precipitation, and the same probability and amount thresholds as the hourly icon are then applied to the day's totals.
* If rain, snow and ice are all forecast, the type is `mixed` (`sleet` without `icon=pirate`). Otherwise the type with the most accumulation is used.
* `thunderstorm` replaces the precipitation icon when the stability score described above is high enough during the precipitation. Full code can be viewed in the [thunderstorm prediction implementation](https://github.com/Pirate-Weather/pirate-weather-code/blob/dev/API/PirateTextHelper.py).

**Visibility and Wind**

The visibility and wind icons are shown if at least one period has at least half of its hours (or three or more hours for longer periods) with that condition. Visibility uses the same fog, smoke, mist and haze rules as the hourly icon, and is only used in periods with winds below 6.7056 m/s. Hours where precipitation is likely (a probability of 25% or more) and heavier than 0.02 mm/h (0.2 mm/h for snow) don't count towards visibility, so haze or fog can still be shown on a day with only possible precipitation.

* If wind speed is at least 6.7056 m/s, then `wind`.

**Cloud Cover**

The median cloud cover is calculated for each period and the most common level (clear, mostly clear, partly cloudy, mostly cloudy or overcast) is chosen as the icon. If every period has a different level, the level of the cloudiest period is used instead.

The cloud cover icon thresholds are the following:

* If cloud cover is greater than 87.5%, then `cloudy`.
* If cloud cover is greater than 37.5% and less than or equal to 87.5%, then `partly-cloudy-day`.
* If cloud cover is 37.5% or less, then `clear-day`.

For additional details, see [issue #3](https://github.com/alexander0042/pirateweather/issues/3).

#### kIndex
**Only on `currently`, `hourly` and `day_night`**. The K-Index (KI) in °C.

#### kIndexMax
**Only on `daily`**. The maximum K-Index for the day.

#### kIndexMaxTime
**Only on `daily`**. The time at which the maximum K-Index for the day occurs, represented in UNIX time.

#### liftedIndex
**Only on `currently`, `hourly` and `day_night`**. The lifted index (LI) in °C.

#### liftedIndexMin
**Only on `daily`**. The minimum lifted index for the day.

#### liftedIndexMinTime
**Only on `daily`**. The point in which the minimum `liftedIndex` occurs represented in UNIX time.

#### lightningCount
**Only on `currently`**. The number of lightning strikes within 15 kilometers (~9.3 miles) of the requested location. Missing (-999) outside satellite lightning coverage, and not included in Time Machine requests. Nearby strikes override the thunderstorm indices to show a thunderstorm summary and icon when precipitation is detected. This override applies to every API version, even though the field is only returned with `version=2`.

#### liquidAccumulation
**Only on `hourly`, `day_night` and `daily`**. The amount of liquid precipitation expected to fall over an hour or a day expressed in centimetres or inches depending on the requested `units`. 

#### moonPhase
**Only on `daily`**. The fractional [lunation number](https://en.wikipedia.org/wiki/New_moon#Lunation_number) for the given day. `0.00` represents a new moon, `0.25` represents the first quarter, `0.50` represents a full moon and `0.75` represents the last quarter.

#### nearestStormBearing
The approximate direction in degrees from the requested location to the nearest storm, with 0° representing true north. This is the direction of the storm, not the direction it is moving. See `nearestStormDistance` for how a storm is found.

#### nearestStormDistance
The approximate distance to the nearest storm in kilometers or miles depending on the requested `units`. A storm is a GFS model cell with at least 0.2 mm/h of precipitation (water equivalent, so about 2 mm/h of snow or 0.2 mm/h of rain), and the distance is calculated from the midpoint of the requested location's GFS model cell to the midpoint of the nearest storm cell. In the `currently` block, satellite lightning strikes within 300 km in the last 15 minutes are used first where satellite coverage is available.

#### ozone
**Only on `currently`, `hourly` and `day_night`**. The density of total atmospheric ozone at a given time in Dobson units.

#### precipAccumulation
**Only on `hourly`, `day_night` and `daily`**. The total amount of precipitation expected to fall over an hour or a day expressed in centimetres or inches depending on the requested `units`. This is the sum of `liquidAccumulation`, `snowAccumulation` and `iceAccumulation`, so snow is counted as snow depth rather than liquid water equivalent. For day 0, this is the precipitation during the remaining hours of the day.

Snow accumulation is estimated using a [density formulation](https://github.com/Pirate-Weather/pirateweather/issues/89), adjusting based on the temperature and wind speed when the snow falls. It tends to be around 1:10, but will vary when it's a warm, slushy snowfall. 

  * 5 cm (50 mm) of snow is forecasted for an hour, `precipAccumulation`, in cm, will return 5.
  * 5 mm of rain is forecasted for an hour, `precipAccumulation`, in cm, will return 0.5.
  * 5 mm of rain and 5 cm of snow is forecasted for an hour, `precipAccumulation`, in cm, will return 5.5. This illustrates the value of using the `liquidAccumulation`, `snowAccumulation`, and `iceAccumulation` parameters instead of `precipAccumulation`.

#### precipIntensity
Precipitation intensity units have been revised to reflect the Dark Sky style. This means that intensity is always reported in **liquid water equivalent**, and this should be reflected when displaying the data.

  * So if 5 cm (50 mm) of snow is forecasted for an hour, `precipIntensity`, in mm, will return 5, as 5 mm of rain provides 50 mm of snow.
    * If 5 mm of rain is forecasted for an hour, `precipIntensity`, in mm, will return 5, for 5 mm of rain.
  * See [this thread for details](https://github.com/Pirate-Weather/pirate-weather-code/pull/53#issuecomment-2661603131).
  * It is **strongly** recommended to use the type specific intensities.

When using data from GEFS/ECMWF, note that for currently/ minutely blocks, modelled intensity is used directly (where available). For hourly/ daily blocks, accumulation is used as the underlying source for this field.


#### precipIntensityError
The standard deviation of the `precipIntensity` across the members of an ensemble model (ECMWF IFS, GEFS, GEPS or REPS).

#### precipIntensityMax
**Only on `day_night` and `daily`**. The maximum value of `precipIntensity` for the given day.

#### precipIntensityMaxTime
**Only on `daily`**. The point in which the maximum `precipIntensity` occurs represented in UNIX time.

#### precipProbability
The probability of precipitation occurring expressed as a decimal between 0 and 1 inclusive.

- Currently `precipProbability` is the chance of precipitation occurring at the requested time.
- Hourly `precipProbability` is the chance of precipitation occurring in that hour.
- Daily and day/night `precipProbability` is the share of ensemble members that forecast precipitation at any hour of the day (or half day). This is never lower than the highest hourly `precipProbability` for that day, and is usually higher because the ensemble members can disagree about when the precipitation falls. For day 0, this is the probability of precipitation during the remaining hours of the day. Time Machine requests use the highest hourly `precipProbability` instead.

You can get a probability >0 with no precipitation. It's because they're sometimes coming from different sources or different models, and the ensemble will sometimes show a chance of something but not confident in any amount. Basically, one is probabilistic, the other deterministic. 

#### precipType
The type of precipitation occurring. If `precipIntensity` is greater than zero this property will have one of the following values: `rain`, `snow`, or `sleet`. For requests with `version=2`, `ice` and `mixed` are also possible values. If `precipIntensity` is zero, the value will be `none`. `sleet` is defined as ice pellets. Without `version=2`, freezing rain and mixed precipitation are also reported as `sleet`. When a model doesn't provide a precipitation type, the type is `rain` or `snow` based on the wet-bulb temperature. For the `daily` block, the following process is used to assess a type when multiple precipitation types are expected:

1. If rain, snow and ice are all forecast, then `mixed`. Otherwise:
2. If more than 1 mm of ice is forecast, then the type of ice that fell more (`sleet` or `ice`). Otherwise:
3. Use the type with the most accumulation.

If querying the API with `version=2` then the precipitation types are expanded to include `ice` and `mixed`. The `ice` precipitation type is defined as freezing rain and `mixed` is defined as `rain`, `snow` and `ice` precipitation occurring.

See [this issue](https://github.com/Pirate-Weather/pirateweather/issues/413) for additional discussion.

#### pressure
The sea-level pressure represented in hectopascals or millibars depending on the requested `units`.

### rainIntensity
The intensity of rain precipitation expressed in millimetres per hour or inches per hour depending on the requested `units`. In the `daily` block this is the average for the day. When using data from GEFS/ECMWF, note that for currently/ minutely blocks, modelled intensity is used directly (where available). For hourly/ daily blocks, accumulation is used as the underlying source for this field.


### rainIntensityMax
**Only on `day_night` and `daily`**. The maximum rain intensity for the given day.

#### snowAccumulation
**Only on `hourly`, `day_night` and `daily`**. The amount of snow (snow depth, not liquid water equivalent) expected to fall over an hour or a day expressed in centimetres or inches depending on the requested `units`. The model's liquid water equivalent is converted to snow depth using a [density formulation](https://github.com/Pirate-Weather/pirate-weather-code/blob/dev/API/PirateTextHelper.py) based on the temperature and wind speed when the snow falls.

### snowIntensity
The intensity of snow (snow depth, not liquid water equivalent) expressed in millimetres per hour or inches per hour depending on the requested `units`. It is calculated as 10 times the liquid water equivalent `precipIntensity`. In the `daily` block this is the average for the day. When using data from GEFS/ECMWF, note that for currently/ minutely blocks, modelled intensity is used directly (where available). For hourly/ daily blocks, accumulation is used as the underlying source for this field.

### snowIntensityMax
**Only on `day_night` and `daily`**. The maximum snow intensity for the given day.

#### smoke
**Only on `currently`, `hourly` and `day_night`.** The amount of near-surface (8 m) smoke represented in µg/m<sup>3</sup>. This comes from the HRRR, and outside the HRRR domain it is estimated from the SILAM fire emissions.

#### smokeMax
**Only on `daily`.** The maximum `smoke` for the given day.

#### smokeMaxTime
**Only on `daily`.** The time in which the maximum `smoke` occurs represented in UNIX time.

#### solar
The Downward Short-Wave Radiation Flux measured in W/m^2.

#### solarMax
**Only on `daily`.** The maximum `solar` for the given day.

#### solarMaxTime
**Only on `daily`.** The time in which the maximum `solar` occurs represented in UNIX time.

#### stationPressure
**Hidden by default behind the `extraVars=stationPressure` queryparam**.
The station pressure represented in hectopascals or millibars depending on the requested `units`.

#### summary
A human-readable summary describing the weather conditions for a given data point. The daily summary is calculated between 6:00 am and 6:00 am the next day local time, and for today it only describes the hours that are left. For Time Machine and future-date requests the daily summary covers the local day from midnight to midnight. For a full list of possible summary values you can view [Appendex A in the translations repository](https://github.com/Pirate-Weather/translations?tab=readme-ov-file#appendix-a-pirate-weather-summary-format).

#### sunriseTime
**Only on `daily`**. The time when the sun rises for a given day represented in UNIX time.

#### sunsetTime
**Only on `daily`**. The time when the sun sets for a given day represented in UNIX time.

#### temperature
The air temperature in degrees Celsius or degrees Fahrenheit depending on the requested `units`

#### temperatureHigh
**Only on `daily`**. The daytime high temperature calculated between 6:01 am and 6:00 pm local time.

#### temperatureHighTime
**Only on `daily`**. The time in which the high temperature occurs represented in UNIX time.

#### temperatureLow
**Only on `daily`**. The overnight low temperature calculated between 6:01 pm and 6:00 am local time.

#### temperatureLowTime
**Only on `daily`**. The time in which the low temperature occurs represented in UNIX time.

#### temperatureMax
**Only on `daily`**. The maximum temperature calculated between 12:00 am and 11:59 pm local time.

#### temperatureMaxTime
**Only on `daily`**. The time in which the maximum temperature occurs represented in UNIX time.

#### temperatureMin
**Only on `daily`**. The minimum temperature calculated between 12:00 am and 11:59 pm local time.

#### temperatureMinTime
**Only on `daily`**. The time in which the minimum temperature occurs represented in UNIX time.

#### time
The time in which the data point begins represented in UNIX time. The `currently` block represents the current time, the `minutely` block is aligned to the top of the minute, the `hourly` block the top of the hour and the `daily` block to midnight of the current day in the current time zone.

#### uvIndex
The measure of UV radiation as represented as an index starting from 0, and may include decimals. In the `daily` block this is the maximum for the day. `0` to `2` is Low, `3` to `5` is Moderate, `6` and `7` is High, `8` to `10` is Very High and `11+` is considered extreme. [See this resource for more information.](https://www.who.int/news-room/questions-and-answers/item/radiation-the-ultraviolet-(uv)-index#:~:text=What%20is%20the%20UV%20index,takes%20for%20harm%20to%20occur.)

#### uvIndexTime
**Only on `daily`**. The time in which the maximum `uvIndex` occurs during the day represented in UNIX time.

#### verticalVelocity
**Only on `currently`, `hourly` and `day_night`**. The vertical pressure velocity (VVEL) in Pa/s. Negative values indicate upward motion; positive values indicate downward motion.

#### verticalVelocityMin
**Only on `daily`.** The minimum `verticalVelocity` for the day.

#### verticalVelocityMinTime
**Only on `daily`.** The time in which the minimum `verticalVelocity` occurs represented in UNIX time.

#### visibility
The visibility in kilometres or miles depending on the requested units. In the `daily` block the visibility is the average visibility for the day. This value is capped at 16.09 kilometres or 10 miles depending on the requested `units`.

#### windBearing
The direction the wind is coming from in degrees, with 0° representing true north (so a north wind blowing from north to south is 0°). In the `daily` block this is the average direction for the day. To convert degrees to a cardinal direction you can refer [to this table](http://snowfence.umn.edu/Components/winddirectionanddegrees.htm).

#### windGust
The wind gust in kilometres per hour or miles per hour or metres per second depending on the requested `units`. In the `daily` block this is the average of the hourly gusts for the day; `windGustTime` gives the time of the highest gust.

#### windGustTime
**Only on `daily`**. The time in which the maximum wind gust occurs during the day represented in UNIX time.

#### windSpeed
The wind speed in kilometres per hour or miles per hour or metres per second depending on the requested `units`. In the `daily` block this is the average wind speed for the day.

