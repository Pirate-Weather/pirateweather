# Home Assistant Integration Documentation

This integration is designed to replace the defunct Dark Sky integration in Home Assistant with a modified and updated, but fully compatible version that relies on the [Pirate Weather API](https://docs.pirateweather.net/en/latest/) instead!

While this integration is designed to be compatible with Dark Sky, the underlying code is significantly different. This version is designed to work with more modern versions of Home Assistant, and relies on asyncio, unified data update coordinators, and setup via the UI! A [legacy branch](https://github.com/alexander0042/pirate-weather-ha/tree/Legacy-Dark-Sky) that is a 1:1 replacement for the previous Dark Sky integration is also available, but is not recommended.

## Installation
There are two methods to install this installation:

### HACS Installation (easiest)

1. Add `https://github.com/Pirate-Weather/pirate-weather-ha` as a custom repository
2. Restart Home Assistant
3. Register for a Pirate Weather API Key here: <https://pirate-weather.apiable.io>
4. Log into the Pirate Weather API interface (<https://pirate-weather.apiable.io>) and subscribe to the API!
5. Add the Pirate Weather on the Integrations page of your Home Assistant Installation following the steps below.

### Manual Installation

1. Using the tool of choice open the directory (folder) for your HA configuration (where you find `configuration.yaml`).
2. If you do not have a `custom_components` directory (folder) there, you need to create it.
3. In the `custom_components` directory (folder) create a new folder called `pirateweather`.
4. Download _all_ the files from the `custom_components/pirateweather/` directory (folder) in this repository.
5. Place the files you downloaded in the new directory (folder) you created.
6. Restart Home Assistant
7. Register for a Pirate Weather API Key here: <https://pirate-weather.apiable.io>
8. Log into the Pirate Weather API interface (<https://pirate-weather.apiable.io>), and subscribe to the API!
9. Add the Pirate Weather on the Integrations page of your Home Assistant Installation following the steps below.

## Configuration

### HACS Configuration

To use the integration, click on the "Add Integration" button on the Integrations page in the Home Assistant Settings and search for Pirate Weather. This will open the add integration UI, shown below.

![Integration_Setup_A](https://github.com/Pirate-Weather/pirate-weather-ha/blob/master/Integration_Setup_A.png?raw=true)

- The *API key* can be received from [Apiable](https://pirate-weather.apiable.io), and is only used to track usage and keep my AWS bills reasonable
- The *Latitude* and *Longitude* for the forecast.
- The update interval the forecast (in seconds). Anything below 900 seconds (15 minutes) is not recommended will likely lead to running out of quota.
- Select **Weather entity**, **Sensors**, or **Weather entity and sensors**.
	- A **Weather Entity** creates the dashboard standard weather card, and can provide a daily and hourly forecast. 
	- **Sensors** will create separate sensors for each condition and forecast time. For example, a sensor for the temperature on hour/day 0 (today), hour/day 1, and hour/day 2, for a total of three sensors. If unsure, start with only the Weather Entity.
		- Note that for alerts to work, sensors need to be selected, along with "alerts" under the monitored conditions. 
		- Note that you must also setup the monitored conditions you would like to create sensors for otherwise no sensors will be created.
		- Note that if you select a monitored condition but don't enable the hourly or daily forecasts it will only create sensors for the current conditions. The exception is the model update times which pull in data from the flags block.
- The language.
- The monitored conditions sensors should be created for. These, and the forecast controls below, appear as soon as sensors are selected.
- Enable daily forecasts to pick which days to create sensors for (Today, Tomorrow, or later days).
- Enable hourly forecasts to pick which hours to create sensors for: specific hour offsets, the next N hours, or regular intervals with a start, end, and spacing. Hour offsets run from 0 to 167; 0 means the current forecast hour, while Next N hours starts at 1.
- A review step shows how many daily and hourly sensors will be created before saving.

![Integration_Setup_B](https://github.com/Pirate-Weather/pirate-weather-ha/blob/master/Integration_Setup_B.png?raw=true)

The collapsed **Advanced** section contains:

- Weather models to exclude from the forecast.
- If sensor entity values should be rounded to the nearest integer.
- The API endpoint.
- And which units the forecast should be in. This integration works with the built-in Home Assistant units; however, this option allows rounding to be used.

New entries are named Pirate Weather automatically. To rename an entry, use its menu under **Settings > Devices & services**. All of these settings, including the API key, can be changed later by opening Pirate Weather under **Settings > Devices & services** and selecting **Configure**.

### YAML Configuration

YAML configuration is still supported, but has been deprecated by Home Assitant and may be removed at some point in the future. If the integration detects an existing YAML integration, it will import and save it, allowing the yaml to be safely removed.

To use the integration via this approach, either add or edit to your `configuration.yaml` file with this block, using the new API key:

```yaml
weather:
  - platform: pirateweather
    api_key: <APIKEY>
    # Additional optional values:
    latitude: Location latitude
    longitude: Location longitude
    mode: "hourly" (default) or "daily"
    

# you can also get a sensor data
sensor:
  - platform: pirateweather
    api_key: <APIKEY>
    scan_interval: '00:15:00'
    monitored_conditions:
      - temperature
      - precip_probability
      - precip_type
      - humidity
      - cloud_cover
      - nearest_storm_distance
      - precip_intensity
      - wind_speed
```

## Sensors
The available sensors for the integration are:

* Summary
* Icon
* Precipitation Type
* Precipitation Intensity
* Precipitation Probability
* Precipitation Accumulation
* Temperature
* Apparent Temperature
* Dew Point
* Humidity
* Wind Speed
* Wind Gust
* Wind Bearing
* Cloud Cover
* Pressure
* Visibility
* Ozone
* Minutely Summary
* Hourly Summary
* Daily Summary
* Temperature High
* Temperature Low
* Apparent Temperature High
* Apparent Temperature Low
* Precip Intensity Max
* UV Index
* Air Quality Index
* Moon Phase
* Sunrise Time
* Sunset Time
* Nearest Storm Distance
* Nearest Storm Bearing
* Alerts
* Time
* Fire Index
* Fire Index Max
* Fire Risk Level
* Smoke
* Smoke Max
* Liquid Accumulation
* Snow Accumulation
* Ice Accumulation
* Daytime High Apparent Temperature Time
* Overnight Low Apparent Temperature Time
* Daytime High Temperature Time
* Low Temperature Time
* HRRR SubH Update Time
* HRRR 0-18 Update Time
* NBM Update Time
* NBM Fire Update Time
* HRRR 18-48 Update Time
* GFS Update Time
* GEFS Update Time
* Current Day Liquid Accumulation
* Current Day Snow Accumulation
* Current Day Ice Accumulation
* Convective Available Potential Energy
* Convective Available Potential Energy Max
* Downward Short-Wave Radiation Flux
* Downward Short-Wave Radiation Flux Max
* Rain Intensity
* Rain Intensity Max
* Snow Intensity
* Snow Intensity Max
* Ice Intensity
* Ice Intensity Max

Full documentation of the different data points is available here [https://docs.pirateweather.net/en/latest/API/data-blocks/#data-point](https://docs.pirateweather.net/en/latest/API/data-blocks/#data-point). A full list of conditions supported by HA is available here [https://www.home-assistant.io/integrations/weather/#condition-mapping](https://www.home-assistant.io/integrations/weather/#condition-mapping).

The only data point that is included in HA but not the API is a described Fire Risk Level, converting from the numeric index to a qualitative term following [this approach](https://cwfis.cfs.nrcan.gc.ca/maps/fm3?type=fwih).


## Frequently Asked Questions
### What is the recommended update frequency?
The default value of 1200 (20 minutes) is fine for most use cases and it's not recommended to go any lower than 900 seconds (15 minutes). The model data that underpins this whole thing has only provides data in 15 minute increments, so while the API interpolates this down to a minute-by-minute data, there isn't much benefit to requesting data faster than that.

### Can I update my API key or update interval after the initial setup?
Yes. Open Pirate Weather under **Settings > Devices & services** and select **Configure**. The API key, location, update interval and other settings can all be edited there. Saving validates the API key before applying the settings and reloads the integration automatically, so no Home Assistant restart is needed.

### After updating to V1.3 I can no longer access forecast attributes directly
In release 2023.9 HA depreciated the forecast attribute and as a result you are not able to access the forecast attributes directly. In order to access them you need to create a template like the following:

```yaml
- trigger:
    - platform: time_pattern
      minutes: "/30"
  action:
    - service: weather.get_forecasts
      data:
        type: daily
      target:
        entity_id: weather.pirateweather
      response_variable: daily
  sensor:
    - name: Pirate Weather Daily
      unique_id: pirateweather_daily
      state: "{{ daily['weather.pirateweather'].forecast[0].condition }}"
      attributes:
        forecast: "{{ daily['weather.pirateweather'].forecast }}"
- trigger:
    - platform: time_pattern
      minutes: "/30"
  action:
    - service: weather.get_forecasts
      data:
        type: hourly
      target:
        entity_id: weather.pirateweather
      response_variable: hourly
  sensor:
    - name: Pirate Weather Hourly
      unique_id: pirateweather_hourly
      state: "{{ hourly['weather.pirateweather'].forecast[0].condition }}"
      attributes:
        forecast: "{{ hourly['weather.pirateweather'].forecast[:24] }}"
```

For more information see [issue #157](https://github.com/Pirate-Weather/pirate-weather-ha/issues/157) and [https://github.com/hg1337/homeassistant-dwd/blob/f47840bfade5ed21781843542674f7ccb6be0ba3/questions_and_answers.md#im-using-a-third-party-weather-card-that-doesnt-support-the-new-forecast-mechanism-can-i-continue-using-it](https://github.com/hg1337/homeassistant-dwd/blob/f47840bfade5ed21781843542674f7ccb6be0ba3/questions_and_answers.md#im-using-a-third-party-weather-card-that-doesnt-support-the-new-forecast-mechanism-can-i-continue-using-it)

### Can I use a dynamic location with the integration?
The integration uses a weather data coordinator that is based on the lat-lon of the setup location, and it sticks with that. What you can do is create a weather template using a rest sensor like so:

````yaml
# setup pirate weather dynamic location
weather:
  - platform: template
    name: "Dynamic Weather Template"
    unique_id: "pw_template"
    attribution_template: "Powered by Pirate Weather"
    temperature_template: "{{ state_attr('sensor.PW_Template_Currently', 'temperature') }}"
    temperature_unit: "°F"
    humidity_template: "{{ state_attr('sensor.PW_Template_Currently', 'humidity')*100 | int }}"
    pressure_template: "{{ state_attr('sensor.PW_Template_Currently', 'pressure') }}"
    pressure_unit: "hPa"
    wind_speed_template: "{{ state_attr('sensor.PW_Template_Currently', 'windSpeed') | int}}"
    wind_speed_unit: "mph"
    ozone_template: "{{ state_attr('sensor.PW_Template_Currently', 'ozone') }}"
    visibility_template: "{{ state_attr('sensor.PW_Template_Currently', 'visibility') }}"
    visibility_unit: "mi"
    precipitation_unit: "in"
    condition_template: >-
      {% if state_attr('sensor.PW_Template_Currently', 'icon') == "clear-night" %}
        clear-night
      {% elif state_attr('sensor.PW_Template_Currently', 'icon') == "clear-day" %}
        sunny
      {% elif state_attr('sensor.PW_Template_Currently', 'icon') == "cloudy" %}
        cloudy
      {% elif state_attr('sensor.PW_Template_Currently', 'icon') == "fog" %}
        fog
      {% elif state_attr('sensor.PW_Template_Currently', 'icon') == "partly-cloudy-day" %}
        partlycloudy
      {% elif state_attr('sensor.PW_Template_Currently', 'icon') == "partly-cloudy-night" %}
        partlycloudy
      {% elif state_attr('sensor.PW_Template_Currently', 'icon') == "rain" %}
        rainy
      {% elif state_attr('sensor.PW_Template_Currently', 'icon') == "snow" %}
        snowy
      {% elif state_attr('sensor.PW_Template_Currently', 'icon') == "sleet" %}
        snowy        
      {% elif state_attr('sensor.PW_Template_Currently', 'icon') == "wind" %}
        windy                                              
      {% endif %}
    forecast_daily_template: >-
      {%set return=namespace(data=[])%}
	      {%for datapoint in state_attr('sensor.forecast_daily', 'data')%}
		{% set condition=datapoint.icon%}
	      {% if datapoint.icon == "clear-day" %}
	      	{%set condition="sunny"%}
	      {% elif datapoint.icon == "partly-cloudy-day" or datapoint.icon == "partly-cloudy-night"%}
	      	{%set condition="partlycloudy"%}
	      {% elif datapoint.icon == "rain" %}
	      	{%set condition="rainy"%}
	      {% elif datapoint.icon == "snow" or datapoint.icon=="sleet"%}
	      	{%set condition="snowy"%}
	      {% elif datapoint.icon == "wind" %}
	      	{%set condition="windy"%}                                           
	      {% endif %}
	      {%set returnPoint=[{'datetime':as_local(as_datetime(datapoint.time)).strftime("%Y-%m-%dT%H:%M:%S")
	      ,'temperature':datapoint.temperatureHigh, 'templow':datapoint.temperatureLow, 'condition':condition,'precipitation':datapoint.precipAccumulation
	      , 'wind_bearing':datapoint.windBearing, 'wind_speed':datapoint.windSpeed}]%}
	      {% set return.data=return.data+returnPoint%}
      {% endfor%}
      {{return.data}}
    forecast_hourly_template: >-
      {%set return=namespace(data=[])%}
      {%for datapoint in state_attr('sensor.forecast_hourly', 'data')%}
	      {% set condition=datapoint.icon%}
	      {% if datapoint.icon == "clear-day" %}
	      	{%set condition="sunny"%}
	      {% elif datapoint.icon == "partly-cloudy-day" or datapoint.icon == "partly-cloudy-night"%}
	      	{%set condition="partlycloudy"%}
	      {% elif datapoint.icon == "rain" %}
	      	{%set condition="rainy"%}
	      {% elif datapoint.icon == "snow" or datapoint.icon=="sleet"%}
	      	{%set condition="snowy"%}
	      {% elif datapoint.icon == "wind" %}
	      	{%set condition="windy"%}                                           
	      {% endif %}
	      {%set returnPoint=[{'datetime':as_local(as_datetime(datapoint.time)).strftime("%Y-%m-%dT%H:%M:%S")
	      ,'temperature':datapoint.temperature,'condition':condition,'precipitation':datapoint.precipAccumulation
	      , 'wind_bearing':datapoint.windBearing, 'wind_speed':datapoint.windSpeed}]%}
	      {% set return.data=return.data+returnPoint%}
      {% endfor%}
      {{return.data}}

rest:
  resource_template: https://api.pirateweather.net/forecast/<API KEY>/{{ state_attr('sensor.gps', 'latitude') }},{{ state_attr('sensor.gps', 'longitude') }}?units=us&exclude=minutely,alerts&extend=hourly
  scan_interval: 300
  sensor:
    - name: "PW_Template_Currently"
      json_attributes_path: "$.currently"
      value_template: "OK"
      json_attributes:
        - summary
        - temperature
        - precipProbability
        - precipType
        - humidity
        - cloudCover
        - nearestStormDistance
        - precipIntensity
        - windSpeed
        - visibility
        - ozone
        - windBearing
        - pressure
        - icon
        - time
    - name: "Forecast Hourly"
      json_attributes_path: "$.hourly"
      value_template: "OK"
      json_attributes:
        - summary
        - icon
        - data
    - name: "Forecast Daily"
      json_attributes_path: "$.daily"
      value_template: "OK"
      json_attributes:
        - summary
        - icon
        - data
````

Thanks to breel007 for posting the template [here](https://github.com/Pirate-Weather/pirate-weather-ha/issues/46#issuecomment-1987148981) and for more information see issues [#46](https://github.com/Pirate-Weather/pirate-weather-ha/issues/46) and [#149](https://github.com/Pirate-Weather/pirate-weather-ha/issues/149)

### Does having multiple integrations setup result in multiple calls to the API?

Yes, every time you setup a new instance of the integration it results in more queries to the API. For more information see [#243](https://github.com/Pirate-Weather/pirate-weather-ha/issues/243#issuecomment-2150104162)

### Can I get the integration to update every time my location changes?

To update the integration whenever your Home Assistant location changes, use this automation. It reloads the integration upon a location change, capped at once every 15 minutes to reduce API calls and prevent exceeding your quota.

```yaml
alias: "Pirate Weather Location Update"
description: "Reloads Pirate Weather on location change, max once every 15 minutes"
mode: single # This ignores new triggers while the actions are running
trigger:
  - platform: event
    event_type: core_config_updated
action:
  - service: homeassistant.reload_config_entry
    target:
      entity_id: weather.pirate_weather # Replace this with the name of your Pirate Weather integration id.
  - delay:
      minutes: 15 # The "Cooldown" period
```

For more information see [issue #534](https://github.com/Pirate-Weather/pirate-weather-ha/issues/534) with the template being posted [here](https://github.com/Pirate-Weather/pirate-weather-ha/issues/534#issuecomment-4322823663).