# Pirate Weather: A Modern, Developer-Centric, Open-Source, Extensively Documented Weather API
<div class="imageContainer">
  <div class="text-block">
    <h1 style="color: white;">Pirate Weather</h1>
  </div>
</div>

[Get an API key](https://pirate-weather.apiable.io/products/weatherdata/plans){ .md-button .md-button--primary }
[Try It Now](TryItNow.md){ .md-button }

## Quick Links
* To [**register for the API**](https://pirate-weather.apiable.io/)
* [Connect the Pirate Weather MCP server](#mcp-server)
* [Get a weather forecast in the Dark Sky style](https://merrysky.net/)
* [Home Assistant Integration](https://github.com/alexander0042/pirate-weather-hacs)
* [API repo](https://github.com/alexander0042/pirateweather)
* [Open Source code repo](https://github.com/Pirate-Weather/pirate-weather-code)
* [Changelog](https://docs.pirateweather.net/en/latest/changelog/)
* [Radar maps](API/radar.md)
* [Status page](https://status.pirateweather.net/)


#### Publications and Press
* [AWS blog post](https://aws.amazon.com/blogs/publicsector/making-weather-forecasts-accessible-serverless-infrastructure-open-data-aws/)
* [TLDR Newsletter](https://tldr.tech/tech/2023-01-11)
* [BoingBoing](https://boingboing.net/2023/01/10/pirate-weather-api-has-more-features.html)
* [Hacker News Front Page](https://news.ycombinator.com/item?id=34329988)

## Who is using Pirate Weather?

- [MerrySky](https://merrysky.net) - Get a Forecast DarkSky Style
- [PW-forecast](https://github.com/ktrue/PW-forecast) and [https://saratoga-weather.org/scripts-PWforecast.php](https://saratoga-weather.org/scripts-PWforecast.php)
- [Breezy Weather](https://github.com/breezy-weather/breezy-weather)
- [Weathergraph](https://weathergraph.app/) - Graphical hour-by-hour forecast & widget for iOS, Apple Watch and mac
- [Pirate Weather for KDE Plasma](https://github.com/txhammer68/pirateWeather) - KDE Plasma 6 weather widget
- [Chrome Pirate Weather Extension](https://chromewebstore.google.com/detail/pirate-weather-extension/akfgfkkfjpbpplibpcffankjdjgpkedd) - Chrome extension for precipitation alerts, forecasts, and saved locations.
- [AccessiWeather](https://github.com/Orinks/AccessiWeather) - Accessible cross-platform weather app with screen-reader-friendly forecasts, alerts, and Pirate Weather support.
- [Temperature Report](https://temperature.report/) - Weather website designed to make it easy to see an overview of upcoming weather.
- [Roam Weather](https://weather.roamapps.com) - Weather app built for outdoor enthusiasts (offline support, multi-location viewing, etc)

## Libraries
- [python-pirate-weather](https://github.com/cloneofghosts/python-pirate-weather) - A thin Python Wrapper for the Pirate Weather API forked from the [forecastio python library](https://github.com/ZeevG/python-forecast.io).
- [pirate-weather-python](https://github.com/Pirate-Weather/pirate-weather-python)

Do you use Pirate Weather? Open a [pull request](https://github.com/Pirate-Weather/pirateweather/compare) to add it to the list.

# Introduction 
Weather forecasts are primarily found using models run by government agencies, but the [outputs](https://weather.gc.ca/grib/what_is_GRIB_e.html) aren't easy to use or in formats built for the web.
To try to address this, I've put together a service that reads weather forecasts and serves it following the [Dark Sky API](https://web.archive.org/web/20200723173936/https://darksky.net/dev/docs) style. 

Before going any farther, I wanted to add a [link to sign up and support this project](https://pirate-weather.apiable.io/products/weatherdata)! Running this on AWS means that it scales beautifully and is much more reliable than if I was trying to host this, but also costs real money. I'd love to keep this project going long-term, but I'm still paying back my student loans, which limits how much I can spend on this! Anything helps, and a $2 monthly donation lets me raise your API limit from 10,000 calls/ month to 20,000 calls per month.

Alternatively, I also have a GitHub Sponsorship page set up on my [profile](https://github.com/sponsors/alexander0042/)! This gives the option to make a one-time donation to contribute this project. This project (especially the free tier) wouldn't be possible without the ongoing support from the project sponsors, so they're the [heros here](https://github.com/sponsors/alexander0042/)! 

<iframe src="https://github.com/sponsors/alexander0042/card" title="Sponsor alexander0042" height="225" width="600" style="border: 0;"></iframe>

## Recent Updates- Winter 2026
Up to version 3.0.1! As always, details are available in the [changelog](https://docs.pirateweather.net/en/latest/changelog/).

* Fix HRRR grid bounds off by one (HTTP 500 at HRRR's northern edge) [PR #873](https://github.com/Pirate-Weather/pirate-weather-code/pull/873).
* Escape alert separators inside the WMO alert text per [PR #870](https://github.com/Pirate-Weather/pirate-weather-code/pull/870).
	* DWD uses ~ for minimum temperature which split the alert and misaligned the columns
* Match catalog sources on the agency without its language suffix per [PR #868](https://github.com/Pirate-Weather/pirate-weather-code/pull/868).
	* DWD (de-dwd-en vs de-dwd-de), Iran and Kazakhstan alerts were never fetched
* Merge overlapping alert areas into one alert instead of listing them separately per [PR #868](https://github.com/Pirate-Weather/pirate-weather-code/pull/868).
* Fix an issue where non-weather alerts were appearing in the alert list per [PR #868](https://github.com/Pirate-Weather/pirate-weather-code/pull/868).
* Fix an issue where the minutely summary wasn't using the `snowIntensity` for snowfall comparisons per [PR #866](https://github.com/Pirate-Weather/pirate-weather-code/pull/866).
* Fix days with only possible precipitation always using cloud cover as the icon per [PR #863](https://github.com/Pirate-Weather/pirate-weather-code/pull/863).
* Count hours with unlikely precipitation as foggy or hazy, so days with only possible precipitation can still show fog or haze per [PR #863](https://github.com/Pirate-Weather/pirate-weather-code/pull/863).
* Use `possible mixed precipitation` when mixed precipitation is unlikely or very light, instead of always `mixed precipitation` as per [PR #863](https://github.com/Pirate-Weather/pirate-weather-code/pull/863).
* Removed possible precipitation summaries from showing in the currently summary
* Fixed satellite `lightningCount` only affecting version 2 summaries per [PR #860](https://github.com/Pirate-Weather/pirate-weather-code/pull/860).
* Fixed an issue where the minutely preciptation type fallback was always rain outside of the HRRR domain per [PR #856](https://github.com/Pirate-Weather/pirate-weather-code/pull/856).
	* The wet bulb temperature is used to determine the type of precipitation if the model doesn't have a type.
* Changed the precipitation type fallback to use the wet bulb temperatre fallback that CFS does per [PR #856](https://github.com/Pirate-Weather/pirate-weather-code/pull/856).
	* The wet bulb temperature is used instead of typing based on air temperature and the precipitation type will be either `rain` or `snow`. This means that between -1C and 1C the type is now no longer always `sleet`.
* Fixed an issue where some models had freezing rain classified as `sleet` and `sleet` classified as `ic`e per [PR #855](https://github.com/Pirate-Weather/pirate-weather-code/pull/855).
* Fixed an issue where REPS/GEPS accumulation always was classifed as the winning precipitation type per [PR #855](https://github.com/Pirate-Weather/pirate-weather-code/pull/855).
	* A day with 1.1 mm of total precipitation with 0.5 mm of `snow` and 0.6 mm of `rain` was classified as 1.1 mm of `ice`. Now 0.5 mm of `snow` is classified under `snow` and 0.6 mm of `rain` is classified as `rain`.
* Fix REPS/GEPS type using the average precipitation type per [PR #855](https://github.com/Pirate-Weather/pirate-weather-code/pull/855).
	* Each wet member now votes for a precipitation type and the most common type wins. Ties are still broken with average accumulation and the type is mixed if second place has 1/3 of the votes of the winner. This fixes an issue where one member with a high amount of freezing rain caused the type to be ice even if more members are forecasting snow.
* Fix the time machine summaries per [PR #855](https://github.com/Pirate-Weather/pirate-weather-code/pull/855).
	* The hourly summary is no longer the most common condition for the day and the daily summary now includes 12am-6am.
* Fix duplicate alerts per [PR #855](https://github.com/Pirate-Weather/pirate-weather-code/pull/855).
* Fix issues with the Malaysia, Vietnam, Israel and Ireland air quality indexes per [PR #852](https://github.com/Pirate-Weather/pirate-weather-code/pull/852).
* Use LibreWXR satellite lightning for the nearest storm parameters per [PR #848](https://github.com/Pirate-Weather/pirate-weather-code/pull/848).
	* `lightningCount` is a new v2 currently field which indicates the number of lightning strikes within 15km of the requested location.
	* The `lightningCount` field is used to override the stability indicators to show the thunderstorm icon.
* Added support for the Regional Deterministic Air Quality Analysis for currenly air quality information per [PR #848](https://github.com/Pirate-Weather/pirate-weather-code/pull/848).
* Fix an issue where GEPS and REPS types used the air temperature for precipitation type when precipitation was below 0.5 mm/h per [PR #843](https://github.com/Pirate-Weather/pirate-weather-code/pull/843).
* Fix an issue where the daily preipitation type defaulted to ice on days where frozen precipitation was mixed with another type per [PR #842](https://github.com/Pirate-Weather/pirate-weather-code/pull/842).
* Changed CFS precipitation type to be calculated based on the wet bulb temperature and estimate its visibility per [PR #836](https://github.com/Pirate-Weather/pirate-weather-code/pull/836) and [PR #837](https://github.com/Pirate-Weather/pirate-weather-code/pull/837).
	* The wet bulb temperature is used instead of typing based on air temperature and the CFS precipitation type will be either `rain` or `snow`.
	* The visibility is estimated based on humidity, precipitation, wind and precipitation type.
* Added support for the Climate Forecast System (CFS) for future forecasts per [PR #835](https://github.com/Pirate-Weather/pirate-weather-code/pull/835).
	* The regular forecast models are used for about the first 9 days, and CFS is used past that out to 6 months from the current date.
	* The CFS long range forecasts are for entertainment purposes only as the model only shows trends and should not be relied on for specific days.
* Added a timestamp which shows the earliest time the models will refresh behind the `version=2` query string per [PR #827](https://github.com/Pirate-Weather/pirate-weather-code/pull/827).
* Changed the API to return only the list of models that supplied data behind the `version=2` query string per [PR #826](https://github.com/Pirate-Weather/pirate-weather-code/pull/826).
* Changed the API to return data for future days instead of retuning a HTTP 400 error per [PR #825](https://github.com/Pirate-Weather/pirate-weather-code/pull/825).
* Changed the daily precipitation probability to be the share of members with measureable precipitation at any hour per [PR #819](https://github.com/Pirate-Weather/pirate-weather-code/pull/819).
* Changed the Canadaian source priority to only include Canada per [PR #805](https://github.com/Pirate-Weather/pirate-weather-code/pull/805).
* Fixed an issue where the daily `sleet` type was being overridden per [PR #805](https://github.com/Pirate-Weather/pirate-weather-code/pull/805).
* Fixed a few daylight savings bugs per [PR #806](https://github.com/Pirate-Weather/pirate-weather-code/pull/806).
* Fixed a few issues with the wind direction handling per [PR #806](https://github.com/Pirate-Weather/pirate-weather-code/pull/806).
* Changed the weekly summaries to state other notable conditions if no precipitation is forecast per [PR #806](https://github.com/Pirate-Weather/pirate-weather-code/pull/806).
* Changed the current day summary to only consider upcoming hours for the summaries per [PR #806](https://github.com/Pirate-Weather/pirate-weather-code/pull/806).
	* Conditions that start from current hour and run until the end of the day will use for the rest of the day. If the current time is 1pm and rain is forecast for the rest of the day instead of stating it will start during the afternoon it will use for the rest of the day.
* Updated the ECMWF ingest to use the new 0.1 degree data per [PR #803](https://github.com/Pirate-Weather/pirate-weather-code/pull/803).
* Changed the Time Machine data source to use our own ERA5 archive per [PR #802](https://github.com/Pirate-Weather/pirate-weather-code/pull/802).
* Added experimental support for the Rapid Refresh Forecast System behind the `include=rrfs` flag.
* Added LibreWXR as a global precipitation source for the currently and minutely forecasts.
* Added support for the new summary texts added in version two of the translations repository per [PR #781](https://github.com/Pirate-Weather/pirate-weather-code/pull/781).
	* There have been new summaries added to help make the summary text less awkward to read.
* Changed the weekly precipitation summaries to be more in-line with the daily precipitation icons. The possible precipitation text is also based on the maximum weekly PoP where there is precipitation.
* Changed the daily summaries to run from 6am to 6am like the daily high and low temperatures do.
	* This means that morning is from 6am to 12pm, afternoon 12pm to 6pm, evening 6pm to 12am and overnight from 12am to 6am the next day.
* Changed the minutely summary to read no precipitation for the hour instead of stating that the current condition will persist for the next hour.
* Performance improvements for the summary generation code.
* Added thunderstorm indicies to GFS and GDPS models. 
* Added an hourly RTMA ingest with 48 hours of history, including precipitation. It is not used in API responses yet.
* Various improvements to the ingest code.

## MCP Server
In addition to the main REST endpoint, Pirate Weather exposes a new, hosted MCP server for apps and agents that support remote streamable HTTP MCP servers. Add it to your MCP client with this URL:

```
https://mcp.pirateweather.net/mcp?apikey=<APIKEY>
```

Replace `<APIKEY>` with your Pirate Weather API key. The MCP server uses the same API key as regular forecast requests, returns Pirate Weather API version 2 style responses, and adds a `timeISO` field next to returned UNIX `time` fields for easier reading.

The available tools include forecast, current weather, hourly forecast, minutely forecast, tomorrow forecast, daily forecast, alerts, historical weather, weather summary, API connection status, and subscription status helpers. Most forecast tools accept `units` and `lang`; supported units are `auto`, `us`, `si`, `ca`, `uk`, and `uk2`.

## Background
This project started from two points: as part of my [PhD](https://coastlines.engineering.queensu.ca/dunexrt), I had to become very familiar with working with NOAA forecast results (<https://orcid.org/0000-0003-4725-3251>). Separately, an old tablet set up as a "Magic Mirror,” and was using a [weather module](https://github.com/jclarke0000/MMM-DarkSkyForecast) that relied on the Dark Sky API, as well as my [Home Assistant](https://www.home-assistant.io/) setup. So when I heard that it was [shutting down](https://blog.darksky.net/dark-sky-has-a-new-home/), I thought, "I wonder if I could do this.” Plus, I love learning new things (<http://alexanderrey.ca/>), and I had been looking for a project to learn Python on, so this seemed like the perfect opportunity!
Spoiler alert, but it was way more difficult than I thought, but learned a lot throughout the process, and I think the end result turned out really well! 

## Why?
This API is designed to be a drop in replacement/ alternative to the Dark Sky API, and as a tool for assessing GFS, HRRR and NBM forecasts via a JSON API. This solves two goals:

1. It will also allow **legacy** applications to continue running after the Dark Sky shutdown, since as Home Assistant Integrations, Magic Mirror cards, and a whole host of other applications that have been developed over the years.
2. For anyone that is interested in knowing **exactly** how your weather forecasts are generated, this is the "show me the numbers" approach, since the data returned is directly from NOAA models, and every processing step I do is [documented](https://blog.pirateweather.net/). There are [lots](https://openweathermap.org/) [of](https://www.theweathernetwork.com) [existing](https://weather.com) [services](https://www.accuweather.com/) that provide custom forecasts using their own unique technologies, which can definitely improve accuracy, but I'm an engineer, so I wanted to be able to know what's going into the forecasts I'm using. If you're the sort of person who wants a [dense 34-page PowerPoint](http://rapidrefresh.noaa.gov/pdf/Alexander_AMS_NWP_2020.pdf) about why it rained when the forecast said it wouldn't, then this might be for you.
3. I wanted to provide a more **community focused** source of weather data. Weather is local, but I'm only in one spot, so I rely on people filing [issues](https://github.com/alexander0042/pirateweather/issues) to help improve the forecast!

