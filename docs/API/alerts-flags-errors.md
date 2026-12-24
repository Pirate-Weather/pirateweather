# Alerts, Flags & Errors

This page describes the fields returned in the `alerts` and `flags` blocks, the response headers included in every API response, and the error codes the API may return.

### Alerts

#### title
A brief description of the alert.

#### regions
An array of strings containing all regions included in the weather alert.

#### severity
Indicates how severe the weather alert is. Possible values are:

* Extreme - Extraordinary threat to life or property
* Severe - Significant threat to life or property
* Moderate - Possible threat to life or property
* Minor - Minimal threat to life or property
* Unknown

#### time
The time in which the alert was issued represented in UNIX time. From the `effective` time.

#### expires
The time in which the alert expires represented in UNIX time. Note: -999 will be returned for alerts without an expires time.

#### description
A detailed description of the alert.

#### uri
A HTTP(S) url in which you can visit for more information about the alert.

### Flags
#### sources
The models used to generate the forecast. With `version=2` only the models that supplied at least one returned value are listed; without it every model that was available for the request is listed. `ETOPO1` is always listed, for the elevation.

#### sourceTimes
The run time (in UTC) of each model listed in `sources`.

#### sourceIDX
**Only returned when `version=2`**. The X,Y coordinate and the lat, lon coordinate for the grid cell used for each model used to generate the forecast. For DWD MOSMIX, the stations in the grid cell are listed instead.

#### nearest-station
Distance to the closest DWD MOSMIX station to your location in kilometres or miles depending on the units. If there are no stations for your location this will return -999.

#### nextUpdate
**Only returned when `version=2`**. The UNIX timestamp of when the earliest expected refresh of any of the models used in the response is. This is an estimate based on each model's usual schedule, so an upstream delay can make a run later. Not included in Time Machine requests.

#### units
Indicates which units were used in the forecasts.

#### version
The version of Pirate Weather used to generate the forecast.

#### processTime
**Only returned when `version=2`**. The time taken to process the request, in microseconds. Only the part of the time below one second is reported, so a request that takes 1.2 seconds returns 200000.

#### ingestVersion
**Only returned when `version=2`**. The ingest version of Pirate Weather used to generate the forecast.

#### nearestCity
**Only returned when `version=2`**. The name of the closest city to your location.

#### nearestCountry
**Only returned when `version=2`**. The name of the closest country to your location.

#### nearestSubNational
**Only returned when `version=2`**. The name of the closest state or province to your location.

### Response Headers

#### Cache-Control
The directive on how the response data can be cached.

#### Ratelimit-Limit
The number of API calls you can do per month.

#### Ratelimit-Remaining
The number of API calls remaining for the month.

#### Ratelimit-Reset
The time in seconds until your rate limit resets.

#### X-Forecast-API-Calls
The number of API calls your key has done for the month.

#### X-Node-Id
Shows which node processed your API call.

#### X-Handler-Time
The time the forecast handler took to process the request in milliseconds, rounded to one decimal place.

#### X-Response-Time
The time taken to process the request in milliseconds.

### Error Codes

#### 400 Bad Request
You may encounter this error if:

* The latitude or longitude is invalid or missing, or the country isn't recognised.
* The time is invalid, or a time more than 25 hours in the past is sent to the forecast endpoint instead of Time Machine.
* A future date is past the forecast horizon.
* A Time Machine request is missing the time.
* The `lang` value isn't a supported language.
* The `days`, `hours`, `blocks` or `*_indices` values are invalid.

#### 401 Unauthorized
You may encounter this error if your API key is not valid, or if you try to query an endpoint it does not have access to.

#### 404 Not Found
You may encounter this error if:

* You query the API using an invalid route, including one with an empty API key or no location.
* The city in a city/country request can't be found.

#### 429 Too Many Requests
You may encounter this error if your API key has hit the quota for the month.

#### 500 Internal Server Error
If the API returns a 500 error you can retry the request to see if the API will return a 500 error again. If the issue persists please check the [GitHub issues](https://github.com/Pirate-Weather/pirateweather/issues) to see if the issue has been reported otherwise create a [bug report](https://github.com/Pirate-Weather/pirateweather/issues/new?assignees=&labels=bug%2CNeeds+Review&projects=&template=report_bug.yml) and the issue will be investigated.


