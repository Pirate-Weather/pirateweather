# Response Examples

This page shows a sample JSON response examples for both the forecast API and the Time Machine API, so you can see what the complete payload looks like before integrating with the API.

### API Response Example
```
	GET https://api.pirateweather.net/forecast/1234567890abcdefghijklmnopqrstuvwxyz/45.42,-74.30?&units=ca
	"latitude": 45.42,
	"longitude": -74.3,
	"timezone": "America/Toronto",
	"offset": -5,
	"elevation": 77,
	"currently": {
		"time": 1762718100,
		"summary": "Light Snow",
		"icon": "snow",
		"nearestStormDistance": 17.88,
		"nearestStormBearing": 270,
		"precipIntensity": 0.5321,
		"precipProbability": 0.61,
		"precipIntensityError": 0.159,
		"precipType": "snow",
		"temperature": -0.88,
		"apparentTemperature": -6.77,
		"dewPoint": -3.5,
		"humidity": 0.82,
		"pressure": 1015.24,
		"windSpeed": 17.73,
		"windGust": 46.84,
		"windBearing": 41,
		"cloudCover": 0.81,
		"uvIndex": 0.38,
		"visibility": 16.09,
		"ozone": 311.75
	},
	"minutely": {
		"summary": "Flurries for the hour.",
		"icon": "snow",
		"data": [
		{
			"time": 1762718100,
			"precipIntensity": 0.5321,
			"precipProbability": 0.61,
			"precipIntensityError": 0.159,
			"precipType": "snow"
		},
	   ...
	  ]
	},
	"hourly": {
		"summary": "Sleet (with a chance of 6–8 cm. of snow) until tomorrow morning and foggy tomorrow afternoon.",
		"icon": "sleet",
		"data": [
			{
				"time": 1762714800,
				"summary": "Light Snow",
				"icon": "snow",
				"precipIntensity": 0.508,
				"precipProbability": 0.47,
				"precipIntensityError": 0.15,
				"precipAccumulation": 0.2985,
				"precipType": "snow",
				"temperature": -0.49,
				"apparentTemperature": -7.05,
				"dewPoint": -3.38,
				"humidity": 0.81,
				"pressure": 1015.9,
				"windSpeed": 21.6,
				"windGust": 35.28,
				"windBearing": 50,
				"cloudCover": 0.93,
				"uvIndex": 0.52,
				"visibility": 4.05,
				"ozone": 313.39
			},
	    	...
		]
	},
	"day_night": {
		"data": [
			{
				"time": 1762678800,
				"summary": "Snow (1–3 cm.) in the afternoon.",
				"icon": "snow",
				"precipIntensity": 0.2345,
				"precipIntensityMax": 1.778,
				"precipProbability": 0.81,
				"precipAccumulation": 1.8828,
				"precipType": "snow",
				"temperature": 0.04,
				"apparentTemperature": -5.22,
				"dewPoint": -4.69,
				"humidity": 0.76,
				"pressure": 1016.93,
				"windSpeed": 16.62,
				"windGust": 28.36,
				"windBearing": 56,
				"cloudCover": 0.87,
				"uvIndex": 0.53,
				"visibility": 10.96,
				"ozone": 314.77
			},
	    	...
		]
	},
	"daily": {
	"summary": "Mixed precipitation today through Wednesday and next Sunday, with high temperatures peaking at 3°C on Thursday.",
	"icon": "sleet",
	"data": [
		{
			"time": 1762664400,
			"summary": "Sleet (with a chance of 6–8 cm. of snow) starting in the afternoon.",
			"icon": "sleet",
			"sunriseTime": 1762688903,
			"sunsetTime": 1762723986,
			"moonPhase": 0.65,
			"precipIntensity": 0.7514,
			"precipIntensityMax": 3.81,
			"precipIntensityMaxTime": 1762732800,
			"precipProbability": 1,
			"precipAccumulation": 7.5957,
			"precipType": "sleet",
			"temperatureHigh": 0.04,
			"temperatureHighTime": 1762704000,
			"temperatureLow": -1.29,
			"temperatureLowTime": 1762732800,
			"apparentTemperatureHigh": -5.22,
			"apparentTemperatureHighTime": 1762704000,
			"apparentTemperatureLow": -7.92,
			"apparentTemperatureLowTime": 1762732800,
			"dewPoint": -3.96,
			"humidity": 0.81,
			"pressure": 1015.02,
			"windSpeed": 15.36,
			"windGust": 26.74,
			"windGustTime": 1762725600,
			"windBearing": 62,
			"cloudCover": 0.89,
			"uvIndex": 1.8,
			"uvIndexTime": 1762704000,
			"visibility": 9.29,
			"temperatureMin": -2.81,
			"temperatureMinTime": 1762664400,
			"temperatureMax": 0.04,
			"temperatureMaxTime": 1762704000,
			"apparentTemperatureMin": -7.92,
			"apparentTemperatureMinTime": 1762732800,
			"apparentTemperatureMax": -5.22,
			"apparentTemperatureMaxTime": 1762704000
		},
	    ...
	  ]
	}
	"alerts": [
		{
			"title": "avertissement de neige en vigueur",
			"regions": [
				"secteur de Soulanges"
			],
			"severity": "Moderate",
			"time": 1762704172,
			"expires": 1762761772,
			"description": "Première bordée de neige de la saison\n\nQuoi : jusqu'à 10 centimètres de neige sont possibles\n\nQuand : d'aujourd'hui à tard ce soir\n\nOù : sud de la province\n\nInformations supplémentaires :\nLa neige pourrait devenir mêlée de grésil par moments. Un court épisode de pluie verglaçante est possible ce soir. Les précipitations se changeront en pluie tard ce soir.\n\nCes conditions pourraient rendre les routes enneigées et glissantes, compliquant ainsi les déplacements dimanche et lundi.\n\n###\n\nLa visibilité sera probablement réduite par moments.\n\nUn avertissement de neige est émis lorsqu’on prévoit des impacts significatifs en raison d’une accumulation de neige.\n\nVeuillez continuer à surveiller les alertes et les prévisions émises par Environnement Canada. Pour signaler du temps violent, envoyez un courriel à meteoQC@ec.gc.ca ou publiez un message sur X en utilisant #meteoqc.",
			"uri": "https://severeweather.wmo.int/v2/cap-alerts/ca-msc-xx/2025/11/09/16/09/12-3372a8228b861e43112cdf50691d180.xml"
		},
	]
	"flags": {
		"sources": [
			"ETOPO1",
			"hrrrsubh",
			"rtma_ru",
			"hrrr_0-18",
			"nbm",
			"ecmwf_ifs",
			"hrrr_18-48",
			"gfs",
			"gefs"
		],
		"sourceTimes": {
			"hrrr_subh": "2025-11-09 17Z",
			"rtma_ru": "2025-11-09 19:30Z",
			"hrrr_0-18": "2025-11-09 17Z",
			"nbm": "2025-11-09 17Z",
			"ecmwf_ifs": "2025-11-09 00Z",
			"hrrr_18-48": "2025-11-09 12Z",
			"gfs": "2025-11-09 12Z",
			"gefs": "2025-11-09 12Z"
		},
		"nearest-station": -999,
		"units": "ca",
		"version": "V3.0.0"
  	}
```

### Time Machine Request
The Time Machine returns historical data from Pirate Weather's own archives. The forecast request can be extended in several ways by adding parameters to the URL. The full set of URL options is:

```
      https://timemachine.pirateweather.net/forecast/[apikey]/[latitude],[longitude],[time]?exclude=[excluded]&units=[unit]&days=[days]&hours=[hours]
      https://timemachine.pirateweather.net/forecast/[apikey]/[city],[country],[time]?exclude=[excluded]&units=[unit]&days=[days]&hours=[hours]
```

Requests are handled based on how old the requested time is:

1. Requests for the last 25 hours use the regular forecast sources, except RRFS, DWD MOSMIX and LibreWXR.
2. Older requests use the [ERA5](../DataSources.md#era5) reanalysis wherever it has data. ERA5 is about 5 days behind real time, so Pirate Weather's GFS history (about 12 days) fills the more recent hours.
3. Within the continental US URMA domain (which also covers parts of southern Canada), [URMA](../DataSources.md#urma) takes priority for requests less than 10 days old.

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
GET https://timemachine.pirateweather.net/forecast/1234567890abcdefghijklmnopqrstuvwxyz/45.42,-74.30,1654056000?&units=ca
{
  "latitude": 45.42,
  "longitude": -74.3,
  "timezone": "America/Toronto",
  "offset": -4.0,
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
	"cloudCover": 1
  },
  "hourly": {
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
    "data": [
      {
        "time": 1654056000,
		"summary": "Rain throughout the day.",
		"icon": "rain",
		"sunriseTime": 1654074749,
		"sunsetTime": 1654130288,
		"moonPhase": 0.06,
		"precipIntensity": 0.3127,
		"precipIntensityMax": 2.9816,
		"precipIntensityMaxTime": 1654088400,
		"precipAccumulation": 0.7526,
		"precipType": "rain",
		"rainIntensityMax": 2.9816,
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
	"nearest-station": 0,
	"units": "ca",
	"version": "V3.0.0"
	}
}
```
