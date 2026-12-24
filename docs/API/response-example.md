# Response Examples

This page shows a sample JSON response examples for both the forecast API and the Time Machine API, so you can see what the complete payload looks like before integrating with the API.

### API Response Example
```
GET https://api.pirateweather.net/forecast/1234567890abcdefghijklmnopqrstuvwxyz/48.38,-89.25?units=ca&include=day_night_forecast
{
	"latitude": 48.38,
	"longitude": -89.25,
	"timezone": "America/Toronto",
	"offset": -5.0,
	"elevation": 189,
	"currently": {
		"time": 1798135140,
		"summary": "Flurries",
		"icon": "snow",
		"nearestStormDistance": 300.0,
		"nearestStormBearing": 33,
		"precipIntensity": 0.1278,
		"precipProbability": 0.72,
		"precipIntensityError": 0.1061,
		"precipType": "snow",
		"temperature": -5.9,
		"apparentTemperature": -9.1,
		"dewPoint": -7.9,
		"humidity": 0.84,
		"pressure": 983.2,
		"windSpeed": 6.71,
		"windGust": 39.15,
		"windBearing": 266,
		"cloudCover": 1.0,
		"uvIndex": 0.26,
		"visibility": 11.97,
		"ozone": 350.0
	},
	"minutely": {
		"summary": "Light snow for the hour.",
		"icon": "snow",
		"data": [
			{
				"time": 1798135140,
				"precipIntensity": 0.1278,
				"precipProbability": 0.72,
				"precipIntensityError": 0.1061,
				"precipType": "snow"
			},
			...
		]
	},
	"hourly": {
		"summary": "Light snow until tonight. 1–3 cm of snow expected.",
		"icon": "snow",
		"data": [
			{
				"time": 1798131600,
				"summary": "Light Snow",
				"icon": "snow",
				"precipIntensity": 0.4332,
				"precipProbability": 0.81,
				"precipIntensityError": 0.2706,
				"precipAccumulation": 0.339,
				"precipType": "snow",
				"temperature": -5.4,
				"apparentTemperature": -13.4,
				"dewPoint": -8.9,
				"humidity": 0.76,
				"pressure": 982.24,
				"windSpeed": 20.14,
				"windGust": 45.45,
				"windBearing": 288,
				"cloudCover": 0.94,
				"uvIndex": 0.27,
				"visibility": 4.74,
				"ozone": 350.0,
				"nearestStormDistance": 27.8,
				"nearestStormBearing": 0
			},
			...
		]
	},
	"day_night": {
		"data": [
			{
				"time": 1798110000,
				"summary": "Foggy in the morning. Light snow in the afternoon.",
				"icon": "fog",
				"precipIntensity": 0.0928,
				"precipIntensityMax": 0.4332,
				"precipProbability": 0.86,
				"precipAccumulation": 0.8397,
				"precipType": "snow",
				"temperature": -4.15,
				"apparentTemperature": -11.32,
				"dewPoint": -8.86,
				"humidity": 0.77,
				"pressure": 983.13,
				"windSpeed": 20.75,
				"windGust": 45.19,
				"windBearing": 290,
				"cloudCover": 0.88,
				"uvIndex": 0.1,
				"visibility": 3.46,
				"ozone": 348.0
			},
			...
		]
	},
	"daily": {
		"summary": "Light snow today, with highs reaching -3°C on Saturday.",
		"icon": "snow",
		"data": [
			{
				"time": 1798088400,
				"summary": "Light snow until night. 1–3 cm of snow expected.",
				"icon": "snow",
				"sunriseTime": 1798120041,
				"sunsetTime": 1798149963,
				"moonPhase": 0.51,
				"precipIntensity": 0.0662,
				"precipIntensityMax": 0.4332,
				"precipIntensityMaxTime": 1798131600,
				"precipProbability": 0.86,
				"precipAccumulation": 1.2472,
				"precipType": "snow",
				"temperatureHigh": -4.15,
				"temperatureHighTime": 1798113600,
				"temperatureLow": -8.15,
				"temperatureLowTime": 1798164000,
				"apparentTemperatureHigh": -11.32,
				"apparentTemperatureHighTime": 1798117200,
				"apparentTemperatureLow": -15.44,
				"apparentTemperatureLowTime": 1798164000,
				"dewPoint": -8.37,
				"humidity": 0.78,
				"pressure": 985.61,
				"windSpeed": 20.62,
				"windGust": 43.31,
				"windGustTime": 1798142400,
				"windBearing": 296,
				"cloudCover": 0.91,
				"uvIndex": 0.27,
				"uvIndexTime": 1798131600,
				"visibility": 4.48,
				"temperatureMin": -8.15,
				"temperatureMinTime": 1798164000,
				"temperatureMax": -0.65,
				"temperatureMaxTime": 1798088400,
				"apparentTemperatureMin": -15.44,
				"apparentTemperatureMinTime": 1798164000,
				"apparentTemperatureMax": -7.01,
				"apparentTemperatureMaxTime": 1798088400
			},
			...
		]
	},
	"alerts": [
		{
			"title": "yellow warning - winter storm - in effect",
			"regions": [
				"City of Thunder Bay"
			],
			"severity": "Moderate",
			"time": 1798125201,
			"expires": 1798164081,
			"description": "Hazardous winter conditions are expected.\n\nWhat:\nReduced visibility in heavy snow and blowing snow.\nAdditional 5 to 10 cm snowfall today.\n\nWhen:\nEnding this evening.\n\nAdditional information:\nFor some areas including the City of Thunder Bay, several hours of mixed precipitation has reduced total snowfall amounts. Strong northerly winds gusting up to 60 km/h could reduce visibility in blowing snow today.\n\n###\n\nTravel will likely be hazardous. Roads and walkways will likely be difficult to navigate. Road closures are possible. Local utility outages are likely.\n\nPlease continue to monitor alerts and forecasts issued by Environment Canada. To report severe weather, send an email to ONstorm@ec.gc.ca or post reports on social media using #ONStorm.",
			"uri": "http://capcp2.naad-adna.pelmorex.com/2026-12-24/2026_12_24T15_13_21_00_00Iurn_oid_2.49.0.1.124.3177565354.2026.xml"
		}
	],
	"flags": {
		"sources": [
			"ETOPO1",
			"hrrrsubh",
			"librewxr",
			"rtma_ru",
			"hrrr_0-18",
			"nbm",
			"dwd_mosmix",
			"ecmwf_ifs",
			"hrrr_18-48",
			"gfs",
			"gefs",
			"hrdps",
			"gdps",
			"geps",
			"reps",
			"raqdps",
			"silam"
		],
		"sourceTimes": {
			"hrrr_subh": "2026-12-24 16Z",
			"librewxr": "2026-12-24 17:50Z",
			"rtma_ru": "2026-12-24 17:15Z",
			"hrrr_0-18": "2026-12-24 16Z",
			"nbm": "2026-12-24 16Z",
			"dwd_mosmix": "2026-12-24 16Z",
			"ecmwf_ifs": "2026-12-24 00Z",
			"hrrr_18-48": "2026-12-24 12Z",
			"gfs": "2026-12-24 12Z",
			"gefs": "2026-12-24 06Z",
			"hrdps": "2026-12-24 12Z",
			"gdps": "2026-12-24 12Z",
			"geps": "2026-12-24 00Z",
			"reps": "2026-12-24 12Z",
			"raqdps": "2026-12-24 12Z",
			"silam": "2026-12-23 00Z"
		},
		"nearest-station": 5.29,
		"units": "ca",
		"version": "V3.0.0"
	}
}
```

### Time Machine Request
The Time Machine returns historical data from Pirate Weather's own archives. The forecast request can be extended in several ways by adding parameters to the URL. The full set of URL options is:

```
      https://timemachine.pirateweather.net/forecast/[apikey]/[latitude],[longitude],[time]?exclude=[excluded]&units=[unit]&days=[days]&hours=[hours]
      https://timemachine.pirateweather.net/forecast/[apikey]/[city],[country],[time]?exclude=[excluded]&units=[unit]&days=[days]&hours=[hours]
```

Requests are handled based on how old the requested time is:

1. For a time in the last 25 hours, you can send the request to `api.pirateweather.net` instead, which answers from the regular forecast sources. Requests to `timemachine.pirateweather.net` never use them, however recent the time is.
2. Time Machine requests use the [ERA5](../DataSources.md#era5) reanalysis wherever it has data. ERA5 is about 5 days behind real time, so Pirate Weather's GFS history (about 12 days) fills the more recent hours.
3. Within the continental US URMA domain (which also covers parts of southern Canada), [URMA](../DataSources.md#urma) takes priority for requests less than 10 days old. URMA is about 7 hours behind real time, so [RTMA](../DataSources.md#rtma) fills the most recent hours.

The response format is the same as the forecast except:

* The `currently` block will refer to the requested time and not the present time.
* The `minutely` block is not included unless `tmextra` is used.
* The `hourly` block will return data from midnight of the requested day for the number of days requested with `days`, so 24 hours per day by default (23 or 25 on a daylight saving time change). Use `hours` (1 to 192) to return a different number of hours; this doesn't change the number of `daily` entries.
* The `day_night` block is not included.
* The `daily` block will return the data for the requested day. Use `days` (1 to 8) to return more days.
* The `alerts` block is not included.
* The `flags` block will show the sources used in the request, the requested `units` and the API version.

When requesting data from the PW archive, the optional `tmextra` query parameter controls which variables are returned. When it is included, same variables that are present in a forecast request (except alerts) are returned. When it is not included (by default), the same range of parameters returned by ERA5 requests is included.

## Response
```
GET https://timemachine.pirateweather.net/forecast/1234567890abcdefghijklmnopqrstuvwxyz/45.42,-74.30,1654056000?units=ca
{
  "latitude": 45.42,
  "longitude": -74.3,
  "timezone": "America/Toronto",
  "offset": -4.0,
  "elevation": 0,
  "currently": {
    "time": 1654056000,
	"summary": "Overcast",
	"icon": "cloudy",
	"precipIntensity": 0,
	"precipType": "none",
	"temperature": 15.2,
	"apparentTemperature": 11.61,
	"dewPoint": 7.57,
	"pressure": 1016.18,
	"windSpeed": 15.23,
	"windGust": 24.4,
	"windBearing": 72,
	"cloudCover": 1,
	"ozone": 316
  },
  "hourly": {
    "summary": "Rain starting in the morning.",
    "icon": "rain",
    "data": [
      {
        "time": 1654056000,
		"summary": "Overcast",
		"icon": "cloudy",
		"precipIntensity": 0,
		"precipAccumulation": 0,
		"precipType": "none",
		"temperature": 15.2,
		"apparentTemperature": 11.61,
		"dewPoint": 7.57,
		"pressure": 1016.18,
		"windSpeed": 15.23,
		"windGust": 24.4,
		"windBearing": 72,
		"cloudCover": 1
      },
     ...
    ]
  },
  "daily": {
    "summary": "Rain starting in the morning.",
    "icon": "rain",
    "data": [
      {
        "time": 1654056000,
		"summary": "Rain starting in the morning.",
		"icon": "rain",
		"sunriseTime": 1654074749,
		"sunsetTime": 1654130288,
		"moonPhase": 0.06,
		"precipIntensity": 0.3127,
		"precipIntensityMax": 2.9816,
		"precipIntensityMaxTime": 1654088400,
		"precipAccumulation": 0.7526,
		"precipType": "rain",
		"temperatureHigh": 16.37,
		"temperatureHighTime": 1654102800,
		"temperatureLow": 12.39,
		"temperatureLowTime": 1654092000,
		"apparentTemperatureHigh": 16.27,
		"apparentTemperatureHighTime": 1654102800,
		"apparentTemperatureLow": 8.47,
		"apparentTemperatureLowTime": 1654077600,
		"dewPoint": 9.87,
		"pressure": 1012.11,
		"windSpeed": 15.03,
		"windGust": 30.69,
		"windGustTime": 1654102800,
		"windBearing": 72,
		"cloudCover": 0.98,
		"temperatureMin": 12.39,
		"temperatureMinTime": 1654092000,
		"temperatureMax": 16.37,
		"temperatureMaxTime": 1654102800,
		"apparentTemperatureMin": 8.47,
		"apparentTemperatureMinTime": 1654077600,
		"apparentTemperatureMax": 16.27,
		"apparentTemperatureMaxTime": 1654102800
      }
    ]
  },
  "flags": {
	"sources": [
		"ETOPO1",
		"era5"
	],
	"sourceTimes": {},
	"nearest-station": -999,
	"units": "ca",
	"version": "V3.0.0"
	}
}
```
